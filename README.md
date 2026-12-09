# Curso Go Rocketseat

## Sobre o projeto

Repositório de estudos em Go, com os projetos práticos feitos ao longo do curso. São 10 projetos independentes que evoluem em dificuldade: começam com uma CLI simples e chegam a APIs REST com banco de dados, testes automatizados, autenticação JWT, processamento em background e um ledger bancário com idempotência.

## Arquitetura

Cada pasta numerada é um projeto Go independente, com seu próprio `go.mod` e seu próprio README. As APIs seguem a mesma organização em camadas:

- **Entrada (`cmd/api`)**: inicia o servidor HTTP e liga as dependências.
- **Handlers ou controllers (`internal/handler`, `internal/controller`, `internal/httpapi`)**: recebem as requisições HTTP e devolvem JSON.
- **Domínio (`internal/domain`)**: modelos e regras de negócio.
- **Repositório ou store (`internal/repository`, `internal/store`)**: acesso aos dados, por trás de uma interface (Repository Pattern com injeção de dependência).
- **Banco**: memória, SQLite ou PostgreSQL, conforme o projeto.

Os projetos mais avançados (07 a 10) concentram a lógica em um único pacote dentro de `internal/`.

## Diagrama

```mermaid
flowchart LR
    C[Cliente HTTP] --> M[cmd/api<br/>servidor net/http]
    M --> H[Handler / Controller]
    H --> D[Domínio<br/>regras]
    H --> R[Repositório<br/>interface]
    R --> MEM[(Memória)]
    R --> SQ[(SQLite)]
    R --> PG[(PostgreSQL)]
```

## Linguagens e tecnologias

| Tipo | Item |
| --- | --- |
| Linguagem | Go 1.22 a 1.24 |
| Linguagem | SQL (migrations) |
| Servidor HTTP | `net/http` (biblioteca padrão) |
| Banco de dados | SQLite, via `modernc.org/sqlite` |
| Banco de dados | PostgreSQL, via `pgx/v5` |
| Segurança | JWT com refresh token, proteção CSRF |
| Testes | `testing` (biblioteca padrão) |
| Ferramentas | Go Modules |

## Como executar

Pré-requisito: Go 1.24 ou superior. Entre na pasta do projeto desejado e rode:

```bash
cd 04-api-usuarios-sqlite
go mod tidy
go run ./cmd/api
```

As APIs sobem em `http://localhost:8080`. Para rodar os testes dos projetos que têm testes:

```bash
go test ./...
```

O projeto 06 precisa de um PostgreSQL local. As instruções estão no README da pasta dele.

## Estrutura de pastas

```text
.
├── 01-conversor-moedas/                  # CLI que converte BRL para outras moedas
├── 02-api-lembretes/                     # CRUD de lembretes com SQLite
├── 03-api-usuarios-memoria/              # CRUD de usuários em memória
├── 04-api-usuarios-sqlite/               # CRUD de usuários com SQLite
├── 05-api-usuarios-sqlite-testes/        # o mesmo CRUD, com testes
├── 06-api-bancaria-postgres/             # contas bancárias com PostgreSQL e CSRF
├── 07-api-auth-jwt-refresh/              # autenticação com JWT e refresh token
├── 08-api-tarefas-paginacao-testes/      # tarefas com filtros e paginação
├── 09-api-worker-background/             # jobs processados em segundo plano
└── 10-api-bancaria-ledger-idempotencia/  # saldo por ledger e idempotência
```

## Detalhes do projeto

| Projeto | O que pratica | Banco |
| --- | --- | --- |
| 01 Conversor de moedas | CLI, argumentos de linha de comando | Nenhum |
| 02 API de lembretes | Repository Pattern, injeção de dependência | SQLite |
| 03 API de usuários em memória | CRUD básico | Memória |
| 04 API de usuários com SQLite | Persistência | SQLite |
| 05 API de usuários com testes | Testes de handler e de store | SQLite |
| 06 API bancária | Migrations, proteção CSRF, smoke tests | PostgreSQL |
| 07 API com JWT | Access token, refresh token, logout | SQLite |
| 08 API de tarefas | Filtros, paginação, ordenação, testes HTTP | SQLite |
| 09 API com worker | Processamento assíncrono em background | SQLite |
| 10 API bancária com ledger | Lançamentos imutáveis, idempotência, transferências | SQLite |

Cada pasta tem um README próprio com as rotas e os exemplos daquele projeto.
