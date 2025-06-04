## 1. Módulo de Autenticação - Descrição

Módulo utilizado para validar o acesso dos usuários do sistema. Esse módulo é responsável tanto pela autenticação em si quanto pela validação dos privilégios de acesso conferidos a cada usuário.

## 2. Requisitos Funcionais

### 2.1 Cadastro e Gerenciamento de Usuários

#### **2.1.1** – O sistema deve permitir o cadastro de novos usuários com as seguintes informações:
- Nome completo
- E-mail (único)
- Senha (com critérios de segurança)
- Perfil de acesso (ver 2.3.1)

O cadastro de usuário poderá ocorrer de duas formas principais:
1. _Primeiro usuário da conta (criado como administrador)_: Esse cadastramento é realizado por meio de uma tela não autenticada disponível via web para novos usuários.
2. _Usuários secundários_: Novos usuários podem ser criados pelo administrador da conta em uma área autenticada.

Regras de negócio:
- O sistema deve impedir o cadastro de usuários com e-mail já existente.
- O sistema deve solicitar confirmação de senha antes do cadastramento.
- O sistema deve utilizar CAPTCHA para impedir cadastramento automatizado.

#### 2.1.2 – O sistema deve permitir a edição e desativação de usuários por administradores.

Regras de Negócio:
- O sistema deve listar todos os usuários cadastrados, com opção de desativação (exclusão lógica) e edição.
- Um usuário desabilitado deve ser apenas excluído logicamente, isto é, permanecendo no banco de dados, mas considerado desativado.
- O sistema deve ter um local que permita a visualização dos usuários desativados, com a possibilidade de reabilitação.

### 2.2 Autenticação

**2.2.1** – O sistema deve permitir que usuários façam login com e-mail e senha.

Regras de negócio:
- O sistema deve solicitar validação por CAPTCHA para impedir ações automatizadas.
- O sistema deve verificar se o usuário está desativado. Se sim, ele não pode conseguir logar, mesmo que as credenciais estejam corretas.
- O sistema deve validar a senha utilizando criptografia segura (ex: MD5).
- O sistema deve manter a sessão autenticada enquanto o usuário estiver ativo, com timeout configurável (ex: 30 minutos de inatividade).
- O sistema deve permitir o logout do usuário a qualquer momento.
- O sistema deve registrar data e hora do último login com sucesso.

### 2.3 Perfis e Controle de Acesso

**2.3.1** – O sistema deve oferecer três níveis de perfil:
- **Administrador**: acesso total a todos os módulos e configurações.
- **Gerente**: acesso ao Módulo de Comunicação (Chat), Módulo de Automatização do Atendimento (funções limitadas) e Módulo de Campanhas.
- **Atendente**: acesso restrito ao Módulo de Comunicação (Chat).

Obs.: Um usuário só pode estar associado a um perfil por vez.

**2.3.2** – O sistema deve permitir a criação de novos perfis com permissões personalizadas (configurável pelo administrador).

**2.3.3** – O sistema deve restringir o acesso a funcionalidades com base no perfil do usuário autenticado.

**2.3.4** – O sistema deve exibir mensagem de acesso negado caso um usuário tente acessar uma funcionalidade para a qual não tem permissão.

### 2.4 Recuperação de Senha

**2.4.1** – O sistema deve permitir a recuperação de senha via e-mail, por meio de um token temporário.

**2.4.2** – O token de recuperação deve expirar após um período configurável (ex: 1 hora).

### 2.5 Auditoria e Logs

**2.5.1** – O sistema deve registrar tentativas de login com falha (usuário, data/hora, IP).

**2.5.2** – O sistema deve permitir a consulta de logs de autenticação por administradores.

---

## 3. Requisitos Não Funcionais

**3.1** – O sistema deve utilizar HTTPS para todas as comunicações.

**3.2** – A senha do usuário deve ser armazenada com hashing seguro.

**3.3** – A interface de login deve ser responsiva (acessível em desktop e dispositivos móveis).

**3.4** – Deve ser utilizado validador do tipo CAPTCHA nas operações de cadastro de usuário e login.

---

## 4. Modelo de Dados

### 4.1. Tabelas Principais

#### 4.1.1. `usuarios`

Armazena os dados dos usuários cadastrados no sistema.

| Campo             | Tipo           | Restrições                          |
|------------------|----------------|-------------------------------------|
| id               | UUID           | PK, gerado automaticamente          |
| nome             | VARCHAR(255)   | NOT NULL                            |
| email            | VARCHAR(255)   | NOT NULL, UNIQUE                    |
| senha_hash       | VARCHAR(255)   | NOT NULL                            |
| ativo            | BOOLEAN        | NOT NULL, padrão: TRUE              |
| perfil_id        | UUID           | FK → perfis(id), NOT NULL           |
| ultimo_login     | TIMESTAMP      | NULL                                |
| criado_em        | TIMESTAMP      | NOT NULL, default CURRENT_TIMESTAMP |
| atualizado_em    | TIMESTAMP      | NOT NULL, default CURRENT_TIMESTAMP |

---

#### 4.1.2. `perfis`

Define os perfis de acesso e permissões no sistema.

| Campo         | Tipo         | Restrições                          |
|---------------|--------------|-------------------------------------|
| id            | UUID         | PK, gerado automaticamente          |
| nome          | VARCHAR(50)  | NOT NULL, UNIQUE (ex: Administrador, Gerente, Usuário) |
| descricao     | TEXT         | NULL                                |
| criado_em     | TIMESTAMP    | NOT NULL, default CURRENT_TIMESTAMP |

---

#### 4.1.3. `tokens_recuperacao`

Gerencia tokens de recuperação de senha para envio por e-mail.

| Campo           | Tipo         | Restrições                          |
|------------------|--------------|-------------------------------------|
| id              | UUID         | PK, gerado automaticamente          |
| usuario_id      | UUID         | FK → usuarios(id), NOT NULL         |
| token           | VARCHAR(255) | NOT NULL, UNIQUE                    |
| criado_em       | TIMESTAMP    | NOT NULL, default CURRENT_TIMESTAMP |
| expiracao       | TIMESTAMP    | NOT NULL                            |
| usado           | BOOLEAN      | NOT NULL, padrão: FALSE             |

---

### 4.2. Relacionamentos

- Um **usuário** pertence a **um único perfil** (`usuarios.perfil_id → perfis.id`).
- Um **perfil** pode estar associado a **vários usuários**.
- A tabela `tentativas_login` pode referenciar um `usuario_id` quando o e-mail é válido, ou deixar como `NULL` em caso de tentativas com e-mails inexistentes.
- A tabela `tokens_recuperacao` registra tokens válidos para um único usuário, com controle de expiração e uso único.