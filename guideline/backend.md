# Guideline — Backend (API .NET 8)

Este documento define as convenções de arquitetura, código e testes para a API do **dotnet-react-finance-tracker**. Serve como referência ao implementar as entidades `User`, `Category` e `Transaction` e os endpoints de dashboard.

## Objetivo do sistema

Controle financeiro (pessoal ou empresarial) para lançar **receitas** e **despesas**, organizá-las em **categorias** e gerar **dashboards agregados** (totais do mês, por categoria, evolução anual). A API expõe endpoints REST autenticados por JWT e é consumida por um frontend React.

## Stack

- **.NET 8** · **ASP.NET Core** WebApi
- **MediatR** (CQRS — Commands, Queries, Handlers)
- **EF Core 8** · **PostgreSQL** (provider Npgsql)
- **Repository Pattern** — interfaces no Domain, implementações no Infrastructure
- **FluentValidation** — validação de Commands/Queries via pipeline do MediatR
- **AutoMapper** — mapeamento Entity ↔ DTO
- **JWT Bearer** para autenticação
- **Serilog** — logging estruturado
- **xUnit** · **FluentAssertions** · **NSubstitute** · **Testcontainers**

## Metodologias

- **Clean Architecture** — dependências apontam para dentro: `WebApi → Application → Domain`. `Infrastructure` depende de `Domain` e é consumida via DI a partir de `WebApi`. Domain não conhece EF Core, ASP.NET ou Npgsql.
- **CQRS com MediatR** — Commands mutam estado; Queries leem. Commands e Queries ficam segregados **mesmo quando triviais**, para deixar a intenção explícita e permitir que `ValidationBehavior` atue como pipeline único.
- **SOLID** — em especial SRP (handlers com uma responsabilidade), DIP (`IRepository<T>` no Domain, implementação em Infrastructure) e OCP (filtros/queries compostas em vez de herança).
- **Repository Pattern** — queries complexas (filtros do dashboard, agregações) vivem no repositório específico; nenhum `IQueryable` vaza para fora da camada Infrastructure.

## Estrutura de projetos

```
api/
├── FinanceTracker.sln
├── src/
│   ├── FinanceTracker.Domain/         (Entities, ValueObjects, Events, Repositories, Exceptions)
│   ├── FinanceTracker.Application/    (Commands, Queries, Handlers, DTOs, Validators, Mapping profiles)
│   ├── FinanceTracker.Infrastructure/ (DbContext, Mappings, Repository impls, Migrations, external services)
│   ├── FinanceTracker.WebApi/         (Controllers, Request/Response DTOs, Middleware, Program)
│   └── FinanceTracker.Common/         (JWT, ValidationBehavior, Logging, extensões de DI)
└── tests/
    ├── FinanceTracker.Unit/           (handlers, validators — sem infra)
    └── FinanceTracker.Integration/    (repositórios contra Postgres efêmero via Testcontainers)
```

Regras de dependência:

- **Domain** — sem dependências externas. Apenas MediatR se houver eventos (`INotification`).
- **Application** — depende de Domain + AutoMapper + FluentValidation + MediatR.
- **Infrastructure** — depende de Domain; registra EF Core e implementações.
- **WebApi** — depende de Application + Infrastructure via DI; nunca referencia EF Core direto.
- **Common** — cross-cutting (JWT, `ValidationBehavior`, extensões de DI).

## Domínio

### Entidades principais

- **User** — dono dos lançamentos (`Id`, `Name`, `Email`, `PasswordHash`).
- **Category** — categoria de receita ou despesa (ex.: *Salário*, *Mercado*, *Aluguel*). Cada usuário pode ter as suas.
- **Transaction** — lançamento financeiro:
  - `Type`: enum `Income` | `Expense`
  - `Amount`: decimal > 0 (o sinal no cálculo vem do `Type`)
  - `Date`: `DateTime` em UTC
  - `Description`: string livre
  - `CategoryId`: FK para Category
  - `UserId`: FK para User (dono)

### Regras de negócio

- `Amount` deve ser **estritamente positivo**. O cálculo de saldo usa o `Type` para decidir sinal; **não** armazenamos valores negativos.
- **Isolamento por usuário** — toda query/filtro de repositório aplica `Where(x => x.UserId == currentUserId)`. Nenhum endpoint expõe dados cruzados entre usuários.
- `Category` não pode ser excluída se houver `Transaction` vinculada — retorna `422 DomainError`.
- `Transaction.Date` deve estar em UTC. Conversão a partir de timezone do client é responsabilidade do frontend.
- Violações de invariante lançam `DomainException` / `BusinessRuleException` e são mapeadas para HTTP 422.

## Fluxo de requisição (CQRS)

```
HTTP request
    │
    ▼
Controller ── Mediator.Send(Command/Query) ──▶ ValidationBehavior (FluentValidation)
                                                    │
                                                    ▼
                                                Handler
                                                    │
                                     ┌──────────────┴──────────────┐
                                     ▼                             ▼
                            Repository(ies)                Domain rules
                                     │                             │
                                     └────────► EF Core ◄──────────┘
                                                    │
                                                    ▼
                                                Postgres
                                                    │
                                                    ▼
                                        DTO (AutoMapper) ──▶ HTTP 200/201
```

## Convenções de API

- Rotas no plural: `/api/Transactions`, `/api/Categories`, `/api/Dashboard/...`.
- Paginação, ordenação e filtros via query string: `_page`, `_size`, `_order`, filtros específicos do recurso (`type`, `categoryId`, `_minDate`, `_maxDate`, `_minAmount`, `_maxAmount`, `description`).
- Respostas envolvidas em envelope `{ data, success, message? }`.
- Todos os endpoints (exceto `/api/Auth/register` e `/api/Auth/login`) exigem JWT Bearer.
- `UserId` **nunca** vem no payload — é sempre lido do token.

## Dashboard

Endpoints de leitura agregados, implementados como Queries:

- `GET /api/Dashboard/summary?month=YYYY-MM` — totais do mês (receitas, despesas, saldo).
- `GET /api/Dashboard/by-category?month=YYYY-MM&type=Expense` — agregado por categoria (para pizza).
- `GET /api/Dashboard/by-month?year=YYYY` — série mensal (para barras/linhas).

Agregações ficam no `ITransactionRepository` (ou em um `IDashboardRepository` dedicado) — **não** no Handler.

## Tratamento de erros

Middleware global mapeia exceções para `{ type, error, detail }`:

| Exceção | HTTP | `type` |
|---|---|---|
| `FluentValidation.ValidationException` | 400 | `ValidationError` |
| `NotFoundException` | 404 | `ResourceNotFound` |
| `DomainException` / `BusinessRuleException` | 422 | `DomainError` |
| `UnauthorizedAccessException` | 401 | `Unauthorized` |
| Outras | 500 | `InternalError` |

Stack traces são logadas (Serilog) e **nunca** retornadas.

## Autenticação

- JWT Bearer em `Authorization: Bearer {token}`.
- `POST /api/Auth/register` cria usuário (senha com bcrypt/PBKDF2).
- `POST /api/Auth/login` emite o token.
- `CurrentUserService` (Common) expõe `UserId` lido do `ClaimsPrincipal`; handlers injetam essa interface em vez de acessar `HttpContext`.

## Persistência

- EF Core 8 com `IEntityTypeConfiguration<T>` por entidade em `FinanceTracker.Infrastructure/Mappings/`.
- Migrations em `FinanceTracker.Infrastructure/Migrations/`.
- Repositórios expostos apenas pelos métodos que a Application precisa — sem `IQueryable` atravessando camadas.
- Concurrency token: `xmin` (shadow property) para PostgreSQL. Um `byte[] RowVersion` literal **não** se autoatualiza no Postgres.
- Datas em UTC no banco (`timestamp with time zone` / `timestamptz`).

## Testes

Dois projetos, ambos em xUnit:

- **Unit** — foco em handlers e validators. Repositórios mockados com NSubstitute. Dados fake com Bogus. Sem Docker.
- **Integration** — repositórios contra Postgres efêmero via Testcontainers. Exige Docker Desktop.

Asserções com FluentAssertions. Padrão AAA. Nomes no formato `Method_Scenario_Expectation`.

## Padrões de código

- Nullable reference types habilitado em todos os projetos.
- `async/await` em toda a pilha de I/O; sem `.Result` ou `.Wait()`.
- DTOs imutáveis (`record`) em Application e WebApi.
- Entidades com setters privados e construtores que validam invariantes.
- Controllers finos — só orquestração via `IMediator`. Nenhuma lógica de negócio ou acesso a `DbContext`.
- Sem retorno de entidades EF em respostas HTTP — sempre mapear para DTO via AutoMapper.
