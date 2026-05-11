# shedxrest

API REST desenvolvida com Spring Boot para gestão de autenticação, cadastro de usuários, catálogo de produtos e operações administrativas.

## Visão Geral

Este projeto implementa uma API backend em Java 17 usando Spring Boot 3.5.10. Ele inclui:

- Autenticação e autorização com JWT
- Registro de usuários e login
- Suporte multi-tenant por `CompanyKey`
- Cadastro e listagem de produtos no catálogo
- Controle de permissões de administrador (promoção/demissão)
- Reset de senha por e-mail
- Endpoints de health check

## Tecnologias

- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- Spring Mail
- JWT (io.jsonwebtoken)
- PostgreSQL

## Estrutura principal

- `com.shedx.shedxrest.auth` — autenticação, registro e usuários
- `com.shedx.shedxrest.security` — configuração de segurança JWT e contexto de tenant
- `com.shedx.shedxrest.catalog` — endpoints de catálogo de produtos
- `com.shedx.shedxrest.adminActions` — ações de administração de usuários
- `com.shedx.shedxrest.PasswordReset` — reset de senha por token
- `com.shedx.shedxrest.core.health` — endpoint de saúde da aplicação

## Endpoints principais

### Públicos

- `GET /health`
  - Retorna status de execução da API
- `GET /catalogs`
  - Lista produtos de uma empresa a partir do header `CompanyKey`
- `POST /auth/login`
  - Faz login do usuário e retorna token JWT
  - Headers: `CompanyKey`
  - Body: `email`, `password`
- `POST /auth/register`
  - Registra um novo usuário
  - Headers: `CompanyKey`
  - Body: `name`, `email`, `password`, `role` (dependendo da implementação)
- `POST /auth/resetrequest`
  - Solicita reset de senha por e-mail
  - Headers: `CompanyKey`
  - Body: `email`
- `POST /auth/reset-password`
  - Atualiza a senha usando token de reset
  - Headers: `CompanyKey`
  - Body: `email`, `token`, `newPassword`

### Requer autenticação

- `GET /users`
  - Lista usuários da empresa autenticada
- `POST /catalogs/register`
  - Cria um produto novo (somente usuários com role `ROLE_ADMIN`)
- `POST /catalogs/edit`
  - Edita produto existente (somente admins)
- `POST /company/promote`
  - Promove usuário para administrador
  - Headers: `CompanyKey`
- `POST /company/demote`
  - Remove permissão de administrador
  - Headers: `CompanyKey`

## Configuração

### Banco de Dados

A aplicação usa PostgreSQL como banco de dados. Configure as propriedades de conexão no `application.properties` ou `application.yml`, por exemplo:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/shedxdb
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### E-mail

Configure o envio de e-mail para reset de senha com as propriedades do Spring Mail:

```properties
spring.mail.host=smtp.exemplo.com
spring.mail.port=587
spring.mail.username=seu_usuario
spring.mail.password=sua_senha
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

### JWT / CompanyKey

A aplicação utiliza `CompanyKey` no cabeçalho HTTP para identificar a empresa e validar operações multi-tenant. Garanta que o header esteja presente nas requisições aos endpoints que exigem organização.

## Como executar

No diretório do projeto:

```bash
mvn clean package
mvn spring-boot:run
```

Ou execute o JAR gerado:

```bash
java -jar target/shedxrest-0.0.1-SNAPSHOT.jar
```

## Observações

- A aplicação está preparada para rodar com Spring Security e filtros JWT.
- Usuários com role `ROLE_ADMIN` podem criar e editar produtos no catálogo.
- O endpoint de catálogo é público para listagem, mas as operações de criação/edição exigem autenticação.

## Estrutura de pastas

- `src/main/java` — código fonte principal
- `src/main/resources` — arquivos de configuração
- `src/test/java` — testes automatizados

## Contato

Este README foi gerado com base na estrutura e nos controllers do projeto. Ajuste as configurações de banco, e-mail e mapeamentos conforme necessário para sua implantação.
