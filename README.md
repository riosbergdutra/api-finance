# FinanceFlow — Backend

API do **FinanceFlow**, responsável pelas regras de negócio, persistência, autenticação e integrações do sistema.

O backend foi desenvolvido em **Java 21** com **Spring Boot 3.5**, organizado para execução local em Docker Compose e preparado com recursos de segurança, observabilidade, testes automatizados e integração com serviços externos.

> Repositório do frontend: [riosbergdutra/front-finance](https://github.com/riosbergdutra/front-finance)

## Visão geral

O serviço disponibiliza a camada de API consumida pela aplicação web e concentra responsabilidades como:

- Autenticação e autorização com Spring Security e Keycloak.
- Sessões no padrão BFF (Backend for Frontend), com suporte a cookies e proteção das rotas.
- Persistência relacional com PostgreSQL e Spring Data JPA.
- Versionamento do banco de dados com Flyway.
- Cache e suporte a dados de sessão com Redis.
- Integração de pagamentos com Stripe.
- Comunicação em tempo real por WebSocket.
- Documentação de API com Springdoc/OpenAPI nos ambientes em que estiver habilitada.
- Monitoramento e health checks com Spring Boot Actuator e métricas Prometheus.

## Stack tecnológica

| Área | Tecnologias |
|---|---|
| Linguagem | Java 21 |
| Framework | Spring Boot 3.5 |
| Segurança | Spring Security, OAuth2 Client, OAuth2 Resource Server, Keycloak |
| Persistência | PostgreSQL, Spring Data JPA, Hibernate |
| Migrações | Flyway |
| Cache e suporte a sessão | Redis |
| Pagamentos | Stripe Java SDK |
| Comunicação | REST, WebSocket |
| Resiliência | Resilience4j |
| Agendamento | Quartz, ShedLock |
| Observabilidade | Actuator, Micrometer, Prometheus, Grafana |
| Testes | JUnit 5, Spring Boot Test, Spring Security Test, Testcontainers, ArchUnit |
| Infraestrutura local | Docker, Docker Compose, Nginx |

## Arquitetura e integrações

Em uma execução local completa, o Compose disponibiliza os seguintes serviços:

- **finance-app:** aplicação Spring Boot.
- **PostgreSQL:** banco de dados principal.
- **Redis:** armazenamento em memória.
- **Keycloak:** provedor de identidade.
- **Nginx:** proxy HTTP.
- **Prometheus e Grafana:** coleta e visualização de métricas.
- **Redis Exporter e Nginx Exporter:** métricas dos serviços de infraestrutura.

O frontend é mantido em repositório separado. Consulte [front-finance](https://github.com/riosbergdutra/front-finance).

## Executar localmente

### Pré-requisitos

- Git
- Docker Engine
- Docker Compose v2
- Java 21 (para executar fora do Docker)
- Maven Wrapper incluído no repositório

### 1. Clonar o projeto

```bash
git clone https://github.com/riosbergdutra/api-finance.git
cd api-finance
```

### 2. Configurar variáveis locais

O `compose.yaml` contém valores de desenvolvimento para facilitar a inicialização local. Antes de usar integrações externas, configure as variáveis correspondentes no ambiente ou em um arquivo local não versionado.

Principais variáveis utilizadas:

| Variável | Finalidade |
|---|---|
| `DATABASE_URL` | URL JDBC do PostgreSQL |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` | Credenciais do banco |
| `REDIS_HOST` / `REDIS_PORT` | Endereço do Redis |
| `REDIS_USERNAME` / `REDIS_PASSWORD` | Credenciais do Redis, quando aplicável |
| `KEYCLOAK_ISSUER_URI` | Issuer do realm do Keycloak |
| `KEYCLOAK_JWK_SET_URI` | Endpoint de chaves públicas JWT |
| `KEYCLOAK_CLIENT_ID` / `KEYCLOAK_CLIENT_SECRET` | Credenciais do cliente OAuth2 |
| `STRIPE_API_KEY` | Chave da API Stripe |
| `STRIPE_PRICE_ID` | Identificador do preço/produto usado pela integração |
| `STRIPE_WEBHOOK_SECRET` | Segredo de assinatura dos webhooks |
| `FRONTEND_URL` | URL pública/local do frontend |
| `AUTH_REDIRECT_URI` | URL de callback de autenticação |
| `CORS_ALLOWED_ORIGINS` | Origens autorizadas pelo CORS |

Nunca versione credenciais reais. Os valores de exemplo do Compose são exclusivamente para desenvolvimento e não devem ser reutilizados em produção.

### 3. Subir a infraestrutura e a aplicação

```bash
docker compose up -d --build
```

Acompanhar os serviços:

```bash
docker compose ps
docker compose logs -f finance-app
```

Para encerrar os containers:

```bash
docker compose down
```

Os dados persistidos ficam nos volumes do Docker. Não use `docker compose down -v` se quiser preservar os dados locais.

### Executar sem Docker

Com PostgreSQL, Redis e Keycloak já disponíveis e configurados:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

No Windows, use `mvnw.cmd` no lugar de `./mvnw`.

## Testes e qualidade

Executar a suíte de verificação:

```bash
./mvnw --batch-mode verify
```

Executar apenas os testes:

```bash
./mvnw test
```

O projeto inclui testes unitários e de integração, testes de segurança e verificações arquiteturais. Testes que usam Testcontainers podem exigir Docker em execução.

## Saúde e observabilidade

Com a aplicação local disponível na porta 8080:

- Liveness: `GET /actuator/health/liveness`
- Readiness: `GET /actuator/health/readiness`
- Health geral: `GET /actuator/health`
- Métricas Prometheus: `GET /actuator/prometheus`

O Compose local também provisiona Prometheus e Grafana. As portas e configurações estão definidas no próprio arquivo `compose.yaml`.

## Configuração por ambiente

Os arquivos de configuração ficam em `src/main/resources`:

- `application.yaml`: configurações comuns.
- `application-dev.yaml`: perfil de desenvolvimento.
- `application-prod.yaml`: perfil de produção, com configuração orientada a variáveis de ambiente.

Para produção, configure todos os segredos e endpoints no gerenciador de variáveis do ambiente de hospedagem. O perfil de produção exige HTTPS para cookies seguros e configura Redis com TLS. Verifique a compatibilidade do serviço Redis contratado antes de ativar esse perfil.

As rotas de documentação OpenAPI/Swagger são desabilitadas no perfil de produção por configuração.

## Segurança

- Não publique arquivos `.env`, tokens, senhas, chaves privadas ou segredos de webhook.
- Use credenciais distintas para desenvolvimento, homologação e produção.
- Configure corretamente o issuer, audience, redirect URI e origens CORS do Keycloak.
- Em produção, utilize HTTPS e cookies seguros.
- Restrinja o acesso de rede ao banco, Redis, métricas e painéis administrativos.
- Não utilize os valores de desenvolvimento do Compose em ambientes públicos.

## Estrutura do projeto

O código principal está em `src/main/java`, os recursos e configurações em `src/main/resources` e os testes em `src/test/java`. Migrações SQL e demais recursos de infraestrutura ficam organizados em seus respectivos diretórios no repositório.

## Repositórios relacionados

- **Backend:** [api-finance](https://github.com/riosbergdutra/api-finance)
- **Frontend:** [front-finance](https://github.com/riosbergdutra/front-finance)

---

Desenvolvido como parte do **FinanceFlow**.
