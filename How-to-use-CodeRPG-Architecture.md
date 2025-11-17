# Docs - Arquitetura Hexagonal Spring Boot

## Estrutura de Pastas

```
src/main/java/samukadev/coderpg/
├── domain/                    # Entidades de negócio (POJOs puros)
├── core/                      # Portas (interfaces)
│   ├── business/             # Portas de casos de uso
│   ├── persistence/          # Portas de repositório
│   ├── integration/          # Portas de integrações externas
│   └── security/             # Portas de segurança
├── business/                  # Adaptadores de casos de uso (implementações)
├── persistence/              # Adaptadores de persistência
│   ├── model/               # Entidades JPA
│   ├── repository/          # Repositories Spring Data
│   ├── adapters/            # Implementações das portas
│   └── mappers/             # Conversores Domain ↔ Entity
├── infrastructure/           # Integrações externas
├── security/                # Implementações de segurança
└── web/                     # Camada HTTP
    ├── controllers/         # REST Controllers
    ├── mappers/            # Conversores Domain ↔ DTO
    ├── model/              # DTOs (Request/Response)
    └── routes/             # Constantes de rotas
```

## Implementando Nova Feature

### 1. Domain (`domain/`)

Crie a entidade de negócio:

```java
@SuperBuilder
@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
public class Task extends AbstractDomain {
    private UUID userId;
    private String title;
    private String description;
    private Boolean completed;
}
```

### 2. Core - Portas (`core/`)

#### Porta de Repositório (`core/persistence/`)

```java
public interface TaskRepositoryPort extends BaseRepositoryPort<Task> {
    List<Task> findByUserId(UUID userId);
    List<Task> findByUserIdAndCompleted(UUID userId, Boolean completed);
}
```

#### Porta de Caso de Uso (`core/business/`)

```java
public interface CreateTaskPort extends Command<Task> {
    // Herda: Task execute(Context context)
}
```

### 3. Persistence (`persistence/`)

#### Entity JPA (`persistence/model/`)

```java
@Entity
@Table(name = "tasks")
@Getter
@Setter
@SuperBuilder
@NoArgsConstructor
public class TaskEntity extends AbstractEntity<UUID> {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private UUID id;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private UserEntity user;
    
    private String title;
    private String description;
    private Boolean completed;
}
```

#### Repository Spring Data (`persistence/repository/`)

```java
public interface TaskRepository extends JpaRepository<TaskEntity, UUID> {
    List<TaskEntity> findByUserId(UUID userId);
    List<TaskEntity> findByUserIdAndCompleted(UUID userId, Boolean completed);
}
```

#### Mapper (`persistence/mappers/`)

```java
@Mapper(componentModel = "spring", builder = @Builder(disableBuilder = true))
public interface TaskMapper {
    
    @Mapping(target = "userId", source = "user.id")
    Task map(TaskEntity source);
    
    @Mapping(target = "user", ignore = true)
    TaskEntity map(Task source);
}
```

#### Adapter (`persistence/adapters/`)

```java
@Repository
@RequiredArgsConstructor
@Transactional
public class TaskRepositoryAdapter implements TaskRepositoryPort {
    
    private final TaskRepository repository;
    private final TaskMapper mapper;
    private final UserRepository userRepository;
    
    @Override
    public Optional<Task> get(UUID id) {
        return repository.findById(id).map(mapper::map);
    }
    
    @Override
    public Task save(Task model) {
        TaskEntity entity = mapper.map(model);
        
        if (model.getUserId() != null) {
            UserEntity user = userRepository.findById(model.getUserId())
                .orElseThrow(() -> new RuntimeException("User not found"));
            entity.setUser(user);
        }
        
        return mapper.map(repository.save(entity));
    }
    
    @Override
    public List<Task> findByUserId(UUID userId) {
        return repository.findByUserId(userId).stream()
            .map(mapper::map)
            .toList();
    }
}
```

### 4. Business - Caso de Uso (`business/`)

```java
@Service
@RequiredArgsConstructor
@Transactional
public class CreateTaskAdapter implements CreateTaskPort {
    
    private final TaskRepositoryPort taskRepository;
    private final UserRepositoryPort userRepository;
    
    @Override
    public Task execute(Context context) {
        UUID userId = context.getProperty("userId", UUID.class);
        String title = context.getProperty("title", String.class);
        String description = context.getProperty("description", String.class);
        
        if (title == null || title.isBlank()) {
            throw new BusinessException("Title is required");
        }
        
        userRepository.get(userId)
            .orElseThrow(() -> new BusinessException("User not found"));
        
        Task task = Task.builder()
            .userId(userId)
            .title(title)
            .description(description)
            .completed(false)
            .active(true)
            .build();
        
        Task saved = taskRepository.save(task);
        
        context.putProperty("taskCreated", true);
        context.putProperty("taskId", saved.getId());
        
        return saved;
    }
}
```

### 5. Web Layer (`web/`)

#### DTOs (`web/model/`)

**Request:**
```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class CreateTaskRequest {
    @NotBlank(message = "Title is required")
    private String title;
    
    private String description;
}
```

**Response:**
```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class TaskResponse {
    private UUID id;
    private String title;
    private String description;
    private Boolean completed;
    private LocalDateTime createdAt;
}
```

#### Mapper (`web/mappers/`)

```java
@Component
public class TaskModelMapper {
    
    public TaskResponse toResponse(Task task) {
        if (task == null) return null;
        
        return TaskResponse.builder()
            .id(task.getId())
            .title(task.getTitle())
            .description(task.getDescription())
            .completed(task.getCompleted())
            .createdAt(task.getCreatedAt())
            .build();
    }
}
```

#### Routes (`web/routes/`)

```java
public interface TasksRoute extends BaseRoute {
    String ROOT = BASE_API + "/tasks";
    String BY_ID = ROOT + "/{id}";
    String COMPLETE = ROOT + "/{id}/complete";
}
```

#### Controller (`web/controllers/`)

```java
@RestController
@RequiredArgsConstructor
public class TaskController {
    
    private final CreateTaskPort createTaskPort;
    private final TaskRepositoryPort taskRepository;
    private final TaskModelMapper mapper;
    private final SecurityUtils securityUtils;
    
    @PostMapping(TasksRoute.ROOT)
    public ResponseEntity<ApiResponse<TaskResponse>> createTask(
            @AuthenticationPrincipal OAuth2User principal,
            @Valid @RequestBody CreateTaskRequest request
    ) {
        UUID userId = securityUtils.getAuthenticatedUserId(principal);
        
        Context context = new Context();
        context.putProperty("userId", userId);
        context.putProperty("title", request.getTitle());
        context.putProperty("description", request.getDescription());
        
        Task task = createTaskPort.execute(context);
        TaskResponse response = mapper.toResponse(task);
        
        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(ApiResponse.success(response, "Task created successfully"));
    }
    
    @GetMapping(TasksRoute.ROOT)
    public ResponseEntity<ApiResponse<List<TaskResponse>>> getTasks(
            @AuthenticationPrincipal OAuth2User principal
    ) {
        UUID userId = securityUtils.getAuthenticatedUserId(principal);
        
        List<Task> tasks = taskRepository.findByUserId(userId);
        List<TaskResponse> response = tasks.stream()
            .map(mapper::toResponse)
            .toList();
        
        return ResponseEntity.ok(ApiResponse.success(response));
    }
}
```

## Context Pattern

O `Context` é usado para passar dados entre camadas:

```java
// Entrada
Context context = new Context();
context.putProperty("userId", userId);
context.putProperty("name", "John");

// Execução
Task result = port.execute(context);

// Saída adicional
Boolean created = context.getProperty("taskCreated", Boolean.class);
```

## Checklist Implementação

- [ ] Criar entidade em `domain/`
- [ ] Criar porta de repositório em `core/persistence/`
- [ ] Criar porta de caso de uso em `core/business/`
- [ ] Criar entity JPA em `persistence/model/`
- [ ] Criar repository Spring Data em `persistence/repository/`
- [ ] Criar mapper em `persistence/mappers/`
- [ ] Criar adapter de repositório em `persistence/adapters/`
- [ ] Criar adapter de caso de uso em `business/`
- [ ] Criar DTOs em `web/model/`
- [ ] Criar mapper web em `web/mappers/`
- [ ] Criar rotas em `web/routes/`
- [ ] Criar controller em `web/controllers/`

## Convenções

- **Domain**: POJOs sem anotações de persistência
- **Ports**: Sempre interfaces, sem implementação
- **Adapters**: Implementam as portas, anotados com `@Service` ou `@Repository`
- **Entities**: Anotações JPA, suffix `Entity`
- **Mappers**: MapStruct ou manual, conversões bidirecionais
- **DTOs**: Request/Response, validações Jakarta
- **Context**: Passagem de dados, evitar acoplamento