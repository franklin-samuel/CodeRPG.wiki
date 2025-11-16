# CODE RPG - DOCUMENTAÇÃO DE FUNCIONALIDADES (MVP)

## 1. Visão Geral
O CodeRPG é uma rede social gamificada, inspirada em elementos de RPG, voltada para
desenvolvedores. O sistema integra atividades do GitHub para gerar experiência (XP), níveis,
evolução de habilidades e progressão de personagem. A interface combina elementos modernos
(como Duolingo) com referências visuais fortes de jogos RPG.

## 2. Público-alvo
Desenvolvedores de software iniciantes, intermediários e avançados que desejam transformar seu dia
a dia de programação em uma experiência gamificada.

## 3. Estrutura Geral do Sistema
O sistema consiste em:
- Login/Registro via OAuth GitHub
- Onboarding com definição de username e classe
- Home com feed + missões
- Perfil do jogador
- Build e Inventário
- Leaderboard e Clãs
- Sistema de Missões
- Sistema de XP, Nível, Streak (Chama Arcana)
- Sidebar fixa estilo RPG

## 4. Fluxo Principal de Login
1. Usuário clica em "Fazer login com GitHub".
2. Redireciona para OAuth GitHub.
3. GitHub confirma autorização.
4. Usuário retorna ao sistema e inicia o onboarding.
5. Etapa 1: Escolhe nome de usuário.
6. Etapa 2: Escolhe classe (Backend Knight, Frontend Mage, Fullstack Warrior, DevOps Assassin,
Mobile Ranger).
7. Usuario é direcionado para Home.

## 5. Regras de XP e Habilidades
### 5.1 XP do Usuário
XP é atribuído ao usuário sempre que uma atividade registrada no GitHub ocorrer:
- Commits
- Pull Requests
- Code Reviews
### 5.2 XP de Skills
No caso de commits, o sistema analisa automaticamente:
- Linguagem utilizada
- Framework predominante
A partir disso, XP é atribuído para:
- Skill de linguagem
- Skill de framework
Skills sobem de nível individualmente.
### 5.3 Skills com Nível
Somente:
- Linguagens
- Frameworks
### 5.4 Skills sem Nível
- Banco de dados
- Cloud
- Tools

## 6. Sistema de Build
A build é composta por slots fixos:
- Linguagem Principal
- Linguagem Secundária
- Framework Principal
- Database
- Cloud
- Tool 1
- Tool 2
O usuário pode equipar/desequipar itens a qualquer momento. Apenas skills equipadas aparecem no
perfil.

## 7. Sistema de Classes
As classes no MVP servem apenas como rótulo temático:
- Backend Knight
- Frontend Mage
- Fullstack Warrior
- DevOps Assassin
- Mobile Ranger
Podem ser alteradas posteriormente via perfil.

## 8. Feed (Home - Seção Principal)
Exibe atividades gerais de todos os usuários, priorizando:
1. Amigos
2. Membros do clã
3. Demais usuários
Tipos de atividades exibidas no MVP:
- Usuário subiu de nível
- Usuário evoluiu uma skill
- Usuário ganhou XP
- Entrada em clã
- Conquista de missão
Posts manuais serão adicionados futuramente.
Home(width) é dividida em:
- 65-70% Feed
- 30-35% Cards de Missões e Informações Gerais

## 09. Sistema de Streak: Chama Arcana
Representa dias consecutivos de atividade registrada no GitHub. Exibe:
- Dias consecutivos
- Perda ou manutenção da chama
Possível exibição visual inspirada em brasa medieval ou tocha mágica.

## 10. Missões
### 10.1 Tipos de Missões
Missões são automáticas e baseadas em atividades do GitHub. Exemplo:
- Realizar 3 commits no dia
- Criar 1 Pull Request na semana
- Revisar código de outro usuário

### 10.2 Mecânica
- Missões são sorteadas a partir de um enum interno.
- Número fixo de missões por dia.
- Recompensa: XP
Missões aparecem na Home e têm página dedicada.

## 11. Clãs
### 11.1 Estrutura
- Um dono
- Sem moderadores no MVP
- Possui lema e bandeira
- Permite vários usuários
### 11.2 Recursos de Clã no MVP
- Exibição da bandeira
- Lema
- Ranking do clã
- Missões de clã (automáticas, mesmo modelo das individuais)

## 12. Leaderboard
### 12.1 Critérios
Ranking baseado em:
- XP total do usuário
### 12.2 Tipos de Ranking
- Ranking individual
- Ranking por clã
- Ranking por skill (exemplo: top usuários em “JavaScript”)

## 13. Perfil do Usuário
Exibe:
- Dados pessoais
- XP total
- Nível
- Classe
- Build equipada
- Skills equipadas (com nível)
Não exibe histórico de atividades no MVP.

## 14. Sidebar
Sidebar fixa com:
- Home
- Missões
- Leaderboard
- Perfil
- Inventário (opcional)
- Menu de configurações e logout (via botão expansível)

## 15. Home Completa (Resumo UX)
A Home combina:
- Feed de atividades
- Cards de Missões
- Card da Chama Arcana
- Card de progresso do nível

## 16. Regras de Navegação
- Sidebar sempre visível
- Páginas internas usam layout limpo com temática RPG
- Onboarding é obrigatório no primeiro login

## 17. Identidade Visual Recomendada
- Forte uso de metáforas RPG
- Ilustrações simples e estilizadas
- Cores vibrantes inspiradas em jogos modernos
- UI responsiva com elementos grandes (como Duolingo)

## 18. Futuras Expansões (Não MVP)
- Posts manuais no feed
- Moderação de clãs
- Itens raros
- Sistema de bosses
- Quests colaborativas