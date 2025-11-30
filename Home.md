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
- **ORM:** SQLAlchemy
- **Inicialização:** `init_db.py`
- **Seed inicial:**
  - Utilizador `root`
  - Evento `Launch Party` com root como participante

---

## 5. Permissões e Roles

- Arquivo principal: `permissions.json`
- Roles:
  - `root`: todas as permissões administrativas
    - `user.create`, `user.view`
    - `group.create`, `group.view_all`, `group.manage_own`, `group.view`
    - `role.create`
    - `event.create`
  - `user`: sem permissões administrativas
- As permissões são verificadas pelo `PermissionManager`.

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

- Arquivo `vars.json`:
  - `DB_URL` → caminho da base de dados SQLite
  - `ALL_PERMISSIONS` → lista de todas permissões possíveis
  - `ROLES_JSON_FILE` → caminho para `permissions.json`

---





