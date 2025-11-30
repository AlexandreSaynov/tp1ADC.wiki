# TP1 Wiki – Sistema de Gestão de Utilizadores, Grupos e Eventos

## 0. Wiki

- Esta wiki serve como referência colaborativa
- Inclui instruções para:
  - Configuração inicial
  - Estrutura de pastas e DB
  - Fluxo de permissões
  - Tarefas futuras e extensões



## 1. Repositório

- **Clonagem:**
```bash
git clone <URL_DO_REPOSITORIO>
cd tp1
```
- **Ramos e fluxo:**
  - `main`: versão estável
  - `feature/<nome-feature>`: funcionalidades isoladas

- **Políticas:**
  - Commits claros e descritivos
  - Pull requests revisados antes do merge
  - Testes manuais ou scripts antes do merge

---

## 2. Estrutura de Pastas

- `app/` – lógica da aplicação
  - `auth.py` – autenticação e registo de utilizadores
  - `menus.py` – menus dinâmicos e handlers
  - `permissions.py` – gestão de roles e permissões
  - `handlers/` – handlers específicos de ações
    - `chats.py` – conversas e chats
    - `check_user.py` – demonstração de informação sobre o utilizador
    - `create_group.py` – criação de grupos
    - `edit_users.py` – edição de utilizadores
    - `events.py` – ações relativas a eventos
    - `login.py` – tratamento de logins
    - `register.py` – registo de novos utilizadores
    - `roles.py` – criação de novas roles
    - `view_group.py` – visualização de grupos
    - `view_users.py` – visualização de utilizadores
    - `_helper.py` – funções auxiliares para seleção de utilizadores
- `db/` – acesso à base de dados
  - `db_controller.py` – controller central da DB
  - `init_db.py` – inicialização e seed da DB
  - `schema.py` – modelos SQLAlchemy
- `vars/dev/` – configuração
  - `permissions.json` – roles e permissões
  - `vars.json` – DB URL e parâmetros gerais
- `docs/build/` – diretoria gerada pelo Sphinx com a documentação HTML
- `main_app.py` – ponto de entrada principal
- `README.md` – documentação inicial


---

## 3. Estruturas de Dados

### User
- Campos: `id`, `username`, `email`, `password_hash`, `access_level`, `created_at`
- Relações:
  - `groups` (muitos-para-muitos)
  - `events` (muitos-para-muitos)

### Group
- Campos: `id`, `group_name`, `owner_id`, `created_at`
- Relações:
  - `users` (muitos-para-muitos via UsersInGroups)

### Event
- Campos: `id`, `event_name`, `description`, `event_time`, `owner_id`
- Relações:
  - `users` (muitos-para-muitos via UsersAttendingEvents)

### Tabelas Associativas
- `UsersInGroups` → relacionamento User ↔ Group
- `UsersAttendingEvents` → relacionamento User ↔ Event

---

## 4. Base de Dados

- **Tipo:** SQLite
- **ORM:** [SQLAlchemy](https://docs.sqlalchemy.org/en/20/)
- **Inicialização:** `init_db.py`
- **Seed inicial:**
  - Utilizador `root`
  - Evento `Launch Party` com root como participante

---


## 5. Permissões e Roles

O arquivo principal de definições de roles e permissões é `permissions.json`.  

- **Roles definidas**:

  - `root` – role administrativa completa, com todas as permissões:
    - `user.create` – criar utilizadores
    - `user.view` – visualizar utilizadores
    - `group.create` – criar grupos
    - `group.view_all` – visualizar todos os grupos
    - `group.manage_own` – gerir grupos próprios
    - `group.view` – visualizar grupos
    - `role.create` – criar novas roles
    - `event.create` – criar eventos

  - `user` – role padrão sem permissões administrativas.

- **Verificação de permissões**:

  Todas as permissões são verificadas dinamicamente através do `PermissionManager` (ou equivalente no `permissions.py`).  
  Cada ação do utilizador é associada a uma permissão específica, conforme definido no `PERMISSION_MAP` do `vars.json`.  
  O sistema bloqueia ações quando a role do utilizador não contém a permissão necessária.

---

## 6. Menus e Interação

- Menu principal adaptável conforme login e role do Utilizador
- Opções disponíveis dependem das permissões
- Suporte para:
  - Gestão de Utilizadores
  - Gestão de grupos
  - Gestão de eventos

---
## 7. Parâmetros importantes

O arquivo `vars.json` contém configurações essenciais da aplicação, incluindo a base de dados, permissões e mapeamento de funcionalidades.

- `DB_URL` → string com o caminho da base de dados SQLite (ex.: `"sqlite:///db/app.db"`)

- `ALL_PERMISSIONS` → lista de todas permissões possíveis no sistema, por exemplo:
  
  - `user.create` – criar utilizadores
  - `user.view` – visualizar utilizadores
  - `group.create` – criar grupos
  - `group.view_all` – ver todos os grupos
  - `group.manage_own` – gerir grupos próprios
  - `group.view` – visualizar grupo
  - `role.create` – criar roles
  - `event.create` – criar eventos
  - `event.view_all` – visualizar todos os eventos

- `ROLES_JSON_FILE` → caminho para o arquivo JSON que define roles e permissões (`"./vars/dev/permissions.json"`)

- `IMPLEMENTED_FEATURES` → mapeamento de funcionalidades implementadas para cada módulo:

  - **Chats**
    - `chat_selection_loop` → “My Chats”
    - `handle_create_chat` → “Create Chat”
  - **Events**
    - `handle_create_event` → “Create Event”
    - `handle_edit_event` → “Edit Event”
    - `handle_view_my_events` → “View My Events”
  - **Users**
    - `handle_view_profile` → “View Profile”
    - `handle_logout` → “Logout”
    - `handle_register_user` → “Create User”
    - `handle_view_all_users` → “View All Users”
  - **Groups**
    - `handle_create_group` → “Create Group”
    - `handle_manage_my_groups` → “Manage My Groups”
  - **Administrative**
    - `handle_create_role` → “Create Role”
    - `handle_view_all_groups` → “View All Groups”
    - `handle_view_all_events` → “View All Events”

- `PERMISSION_MAP` → mapeamento entre handlers e permissões necessárias:

  - `handle_register_user` → `user.create`
  - `handle_view_all_users` → `user.view`
  - `handle_create_group` → `group.create`
  - `handle_view_all_groups` → `group.view_all`
  - `handle_view_group` → `group.view`
  - `handle_create_role` → `role.create`
  - `handle_create_event` → `event.create`
  - `handle_view_all_events` → `event.view_all`

---





