## 1. Módulo de Autenticação - Descrição

Módulo utilizado para validar o acesso dos usuários do sistema. Esse módulo é responsável tanto pela autenticação em si quanto pela validação dos privilégios de acesso conferidos a cada usuário.

## 2. Requisitos Funcionais

### 2.1 Cadastro e Gerenciamento de Usuários

- **RF01** – O sistema deve permitir o cadastro de novos usuários com as seguintes informações:
  - Nome completo
  - E-mail (único)
  - Senha (com critérios de segurança)
  - Perfil de acesso (ver RF09)

- **RF02** – O sistema deve permitir a edição e desativação de usuários por administradores.

- **RF03** – O sistema deve impedir o cadastro de usuários com e-mail já existente.

### 2.2 Autenticação

- **RF04** – O sistema deve permitir que usuários façam login com e-mail e senha.

- **RF05** – O sistema deve validar a senha utilizando criptografia segura (ex: bcrypt).

- **RF06** – O sistema deve manter a sessão autenticada enquanto o usuário estiver ativo, com timeout configurável (ex: 30 minutos de inatividade).

- **RF07** – O sistema deve permitir o logout do usuário a qualquer momento.

- **RF08** – O sistema deve registrar data e hora do último login com sucesso.

### 2.3 Perfis e Controle de Acesso

- **RF09** – O sistema deve oferecer pelo menos três níveis de perfil:
  - **Administrador**: acesso total a todos os módulos e configurações.
  - **Gerente**: acesso ao Módulo de Comunicação (Chat), Módulo de Automatização do Atendimento (funções limitadas) e Módulo de Campanhas.
  - **Atendente**: acesso restrito ao Módulo de Comunicação (Chat).
  - Obs.: Um usuário só pode estar associado a um perfil por vez.

- **RF10** – O sistema deve permitir a criação de novos perfis com permissões personalizadas (configurável pelo administrador).

- **RF11** – O sistema deve restringir o acesso a funcionalidades com base no perfil do usuário autenticado.

- **RF12** – O sistema deve exibir mensagem de acesso negado caso um usuário tente acessar uma funcionalidade para a qual não tem permissão.

### 2.4 Recuperação de Senha

- **RF13** – O sistema deve permitir a recuperação de senha via e-mail, por meio de um token temporário.

- **RF14** – O token de recuperação deve expirar após um período configurável (ex: 1 hora).

### 2.5 Auditoria e Logs

- **RF15** – O sistema deve registrar tentativas de login com falha (usuário, data/hora, IP).

- **RF16** – O sistema deve permitir a consulta de logs de autenticação por administradores.

---

## 3. Requisitos Não Funcionais

- **RNF01** – O sistema deve utilizar HTTPS para todas as comunicações.

- **RNF02** – A senha do usuário deve ser armazenada com hashing seguro.

- **RNF03** – A interface de login deve ser responsiva (acessível em desktop e dispositivos móveis).

---

## 4. Regras de Negócio

- **RN01** – Um usuário desativado não pode acessar o sistema, mesmo que suas credenciais estejam corretas.

- **RN02** – Um usuário pode estar associado a apenas um perfil por vez.

- **RN04** – Após 5 tentativas de login com falha, o sistema deve bloquear temporariamente o usuário por 15 minutos.

- **RN05** – O e-mail cadastrado será utilizado como identificador único para login e comunicação do sistema com o usuário.


