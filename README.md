# dotnet-react-finance-tracker

Sistema de **controle financeiro** (pessoal ou empresarial) para lançar receitas e despesas e visualizar dashboards gráficos. API REST em **.NET 8** seguindo **Clean Architecture + CQRS + SOLID**, consumida por um frontend **React + TypeScript** com **React Query** e gráficos em **Recharts**.

## Stack

### Backend

- **.NET 8** · **ASP.NET Core** WebApi
- **MediatR** (CQRS — Commands, Queries, Handlers)
- **Entity Framework Core 8** · **PostgreSQL** (provider Npgsql)
- **Repository Pattern** — interfaces no Domain, implementações no Infra
- **FluentValidation** — validação de Commands/Queries
- **AutoMapper** — mapeamento Entity ↔ DTO
- **JWT Bearer** para autenticação
- **Serilog** — logging estruturado
- **xUnit** · **FluentAssertions** · **NSubstitute**

### Frontend

- **React 18** + **TypeScript** (strict)
- **Vite** — build e dev server
- **React Query** (TanStack Query) — cache e estado de servidor
- **React Router** — roteamento
- **React Hook Form** + **Zod** — formulários tipados e validação
- **Recharts** — gráficos (barras, linhas, pizza)
- **Axios** — cliente HTTP
- **Vitest** + **React Testing Library** — testes

## Pré-requisitos

- **.NET 8 SDK**
- **Node.js 20+** e **npm** (ou pnpm)
- **Docker Desktop** — recomendado para PostgreSQL em dev
- **dotnet-ef** tool:

  ```bash
  dotnet tool install --global dotnet-ef
  ```

## Estrutura do repositório

```
dotnet-react-finance-tracker/
├── api/                              (solution .NET 8)
│   ├── src/
│   │   ├── FinanceTracker.Domain/        (Entidades, interfaces de repositório, eventos)
│   │   ├── FinanceTracker.Application/   (Commands, Queries, Handlers, DTOs, Validators)
│   │   ├── FinanceTracker.Infrastructure/ (EF Core, repositórios, migrations)
│   │   ├── FinanceTracker.WebApi/        (Controllers, middlewares, Program)
│   │   └── FinanceTracker.Common/        (Cross-cutting — JWT, validação, logging)
│   └── tests/
│       ├── FinanceTracker.Unit/          (handlers, validators — sem infra)
│       └── FinanceTracker.Integration/   (repositórios contra Postgres efêmero)
└── front/                            (app React + Vite)
    └── src/
        ├── api/                      (cliente axios, chamadas por recurso)
        ├── components/               (componentes reutilizáveis — Button, Input, Modal)
        ├── features/
        │   ├── auth/                 (login, registro, contexto de auth)
        │   ├── transactions/         (CRUD de receitas e despesas)
        │   ├── categories/           (categorias de lançamentos)
        │   └── dashboard/            (gráficos Recharts, KPIs)
        ├── hooks/                    (hooks customizados — useAuth, etc.)
        ├── lib/                      (query client, utilitários)
        ├── routes/                   (configuração React Router)
        └── types/                    (tipos TypeScript compartilhados)
```

## Executando o backend

A partir da raiz do repositório:

```bash
# 1. Subir PostgreSQL
docker-compose up -d financetracker.database

# 2. Aplicar migrations
dotnet ef database update \
  --project api/src/FinanceTracker.Infrastructure \
  --startup-project api/src/FinanceTracker.WebApi

# 3. Rodar a API
dotnet run --project api/src/FinanceTracker.WebApi --launch-profile http
```

Endpoints ao subir:

- Health: http://localhost:5000/health
- Swagger UI: http://localhost:5000/swagger

### Conexão com o banco

O `docker-compose.yml` publica Postgres na porta **5432** (ajustável). Credenciais de dev e a connection string ficam em [api/src/FinanceTracker.WebApi/appsettings.json](api/src/FinanceTracker.WebApi/appsettings.json).

Exemplo:

```json
"DefaultConnection": "Host=localhost;Port=5432;Database=finance_tracker;Username=finance;Password=finance@dev"
```

## Executando o frontend

```bash
cd front
npm install
npm run dev
```

App disponível em http://localhost:5173. A URL da API fica em `front/.env` (ex.: `VITE_API_URL=http://localhost:5000`).

## Autenticação

Todos os endpoints (exceto `/api/Auth/register` e `/api/Auth/login`) exigem **JWT Bearer**.

### 1. Registrar usuário

```bash
curl -X POST http://localhost:5000/api/Auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Felipe",
    "email": "felipe@financetracker.test",
    "password": "Senha@123"
  }'
```

### 2. Login

```bash
curl -X POST http://localhost:5000/api/Auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "felipe@financetracker.test", "password": "Senha@123"}'
```

Copie o `data.token` e use em `Authorization: Bearer {token}` (ou no botão **Authorize** do Swagger).

O frontend armazena o token em `localStorage` e um interceptor Axios injeta o header automaticamente.

## Domínio

### Entidades principais

- **User** — dono dos lançamentos.
- **Category** — categoria de receita ou despesa (ex.: *Salário*, *Mercado*, *Aluguel*). Usuário pode criar as suas.
- **Transaction** — lançamento financeiro com:
  - `type`: `Income` (receita) ou `Expense` (despesa)
  - `amount`: valor (sempre positivo; o `type` define o sinal no cálculo)
  - `date`: data da ocorrência
  - `description`: descrição livre
  - `categoryId`: categoria associada
  - `userId`: dono do lançamento

### Regras

- `amount` deve ser > 0. O tipo (`Income`/`Expense`) determina se soma ou subtrai no saldo.
- Um usuário só acessa os próprios lançamentos e categorias (isolamento por `userId` em toda query).
- Categoria não pode ser excluída se houver lançamentos vinculados — retorna 422.
- Data de lançamento não pode estar no futuro além de um limite configurável (padrão: sem restrição).

## API — endpoints principais

### Categorias

| Método + Rota | Status |
|---|---|
| `POST /api/Categories` | 201 / 400 / 422 |
| `GET /api/Categories` | 200 |
| `GET /api/Categories/{id}` | 200 / 404 |
| `PUT /api/Categories/{id}` | 200 / 400 / 404 / 422 |
| `DELETE /api/Categories/{id}` | 204 / 404 / 422 |

### Transações (receitas/despesas)

| Método + Rota | Status |
|---|---|
| `POST /api/Transactions` | 201 / 400 / 422 |
| `GET /api/Transactions` | 200 |
| `GET /api/Transactions/{id}` | 200 / 404 |
| `PUT /api/Transactions/{id}` | 200 / 400 / 404 / 422 |
| `DELETE /api/Transactions/{id}` | 204 / 404 |

### Dashboard

| Método + Rota | Status | Descrição |
|---|---|---|
| `GET /api/Dashboard/summary?month=2026-04` | 200 | Totais do mês: receitas, despesas, saldo |
| `GET /api/Dashboard/by-category?month=2026-04&type=Expense` | 200 | Agregado por categoria (pizza) |
| `GET /api/Dashboard/by-month?year=2026` | 200 | Série mensal (linha/barra) |

### Exemplo — criar transação

```bash
curl -X POST http://localhost:5000/api/Transactions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "type": "Expense",
    "amount": 249.90,
    "date": "2026-04-20",
    "description": "Compra mensal no mercado",
    "categoryId": "11111111-1111-1111-1111-111111111111"
  }'
```

Resposta:

```json
{
  "data": {
    "id": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
    "type": "Expense",
    "amount": 249.90,
    "date": "2026-04-20",
    "description": "Compra mensal no mercado",
    "category": { "id": "11111111-...", "name": "Mercado" }
  },
  "success": true
}
```

### Listagem com filtros

```bash
curl "http://localhost:5000/api/Transactions?_page=1&_size=20&_order=date%20desc&type=Expense&_minDate=2026-04-01&_maxDate=2026-04-30" \
  -H "Authorization: Bearer $TOKEN"
```

Query params: `_page`, `_size`, `_order`, `type`, `categoryId`, `_minDate`, `_maxDate`, `_minAmount`, `_maxAmount`, `description` (partial, case-insensitive).

## Tratamento de erros

Um middleware global mapeia exceções para um payload consistente `{ type, error, detail }`:

| Exceção | HTTP | `type` |
|---|---|---|
| `FluentValidation.ValidationException` | 400 | `ValidationError` |
| `NotFoundException` | 404 | `ResourceNotFound` |
| `DomainException` / `BusinessRuleException` | 422 | `DomainError` |
| `UnauthorizedAccessException` | 401 | `Unauthorized` |
| Demais `Exception` | 500 | `InternalError` |

Stack traces nunca vão na resposta; são logados via Serilog.

## Arquitetura

### Camadas (Clean Architecture)

```
   WebApi  ─────────▶  Application  ─────────▶  Domain
     │                      │                     ▲
     │                      └──▶  Infrastructure ─┘
     └─────────────────▶  Infrastructure (via DI)
```

- **Domain** — entidades, Value Objects, interfaces de repositório, exceções de domínio. Sem dependências externas.
- **Application** — Commands, Queries, Handlers (MediatR), DTOs, Validators (FluentValidation). Depende só de Domain.
- **Infrastructure** — EF Core, implementações de `IRepository<T>`, migrations, serviços externos (se houver).
- **WebApi** — Controllers finos; toda lógica passa por `IMediator`.
- **Common** — cross-cutting (JWT, `ValidationBehavior`, extensões de DI).

### Fluxo CQRS (POST /api/Transactions)

```
HTTP request
    │
    ▼
TransactionsController ── Mediator.Send(CreateTransactionCommand) ──▶ ValidationBehavior
                                                                          │
                                                                          ▼
                                                             CreateTransactionHandler
                                                                          │
                                                          ┌───────────────┴────────────────┐
                                                          ▼                                ▼
                                                ICategoryRepository              ITransactionRepository
                                                  (verificar se                    (persistir a nova
                                                   category existe)                 transação)
                                                          │                                │
                                                          └────────────► EF Core ◄─────────┘
                                                                          │
                                                                          ▼
                                                                       Postgres
                                                                          │
                                                                          ▼
                                                           TransactionDto (AutoMapper) ──▶ HTTP 201
```

### Repository Pattern

- Interfaces `IRepository<T>` (genérico) + repositórios específicos (`ITransactionRepository`, `ICategoryRepository`) no **Domain**.
- Implementações EF Core no **Infrastructure**.
- Queries complexas (filtros, agregações do dashboard) ficam no repositório específico, não vazam `IQueryable` para fora.

## Frontend — pontos-chave

- **React Query** gerencia cache e revalidação de listagens/recursos; mutations invalidam as queries relacionadas.
- **React Hook Form + Zod** em todos os formulários; schemas Zod espelham os Commands do backend e são a fonte única de validação no client.
- **Recharts** para os dashboards:
  - `PieChart` — despesas por categoria
  - `BarChart` / `LineChart` — evolução mensal de receitas e despesas
  - `AreaChart` — saldo acumulado
- **Axios interceptor** injeta o JWT e trata 401 (redireciona para `/login`).
- **React Router** com rotas protegidas por um guard que checa a presença/validade do token.
- **Vitest + RTL** para testes — foco em formulários, hooks de dados e componentes de gráfico (smoke tests).

## Testes

Backend:

```bash
cd api
dotnet test
```

Projetos:

- **FinanceTracker.Unit** — handlers e validators; repositórios mockados com NSubstitute.
- **FinanceTracker.Integration** — repositórios contra Postgres efêmero via Testcontainers. Exige Docker Desktop.

Frontend:

```bash
cd front
npm run test
```

## Decisões / notas

- **Clean Architecture estrita** — Domain não referencia EF Core, ASP.NET nem Npgsql. Migrar de Postgres para outro provider exige alterações apenas em Infrastructure.
- **CQRS com MediatR** — Commands e Queries separados mesmo quando triviais, para manter a intenção explícita e o `ValidationBehavior` como pipeline único.
- **DTOs por camada** — `Command`/`Query` (Application) ↔ `Entity` (Domain) ↔ `Response DTO` (WebApi). AutoMapper cuida do mapeamento; nada de retornar entidades pelo endpoint.
- **React Query como estado do servidor** — nada de Redux para dados da API; Redux/Context ficam reservados para estado realmente global do client (auth, tema).
- **Validação em dois lados** — Zod no front impede submissão inválida e dá UX imediata; FluentValidation no back é a verdade final.
- **Isolamento por usuário** — todo `GET` e filtro de repositório aplica `Where(x => x.UserId == currentUserId)` para impedir que um usuário enxergue dados de outro.
- **Datas em UTC** — datas são persistidas em UTC no banco; o frontend formata no timezone local.
