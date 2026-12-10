---
name: go-project-layout
description: Estrutura de pacotes para serviços Go (cmd/ com cobra, internal/ em camadas, fx para DI). Use ao criar um serviço novo, adicionar um pacote, um handler, usecase, repository ou client, ou quando não souber onde um arquivo deve morar.
---

# Layout de serviço Go

## Árvore padrão

```
main.go                 # só chama cmd.Execute()
cmd/                    # um arquivo por subcomando cobra: root.go, grpc.go, http.go, worker.go, migrate.go
internal/
  config/               # struct de config + carregamento (env/yaml)
  constants/            # constantes e enums de domínio
  models/               # entidades de domínio, sem I/O
  interfaces/           # TODAS as interfaces consumidas entre camadas (fonte do mockery)
  failures/             # erros sentinela / tipos de erro do domínio
  handlers/             # HTTP: valida entrada, chama usecase, mapeia erro -> status
  grpcserver/           # gRPC: idem handlers
  usecases/             # orquestração; regra de negócio pura fica em funções/pacotes de domínio
  repositories/         # acesso a banco (sqlx/pgx); nada de regra de negócio
  clients/              # clientes de outros serviços (gRPC/HTTP)
  publishers/ workers/  # Kafka/SQS: produtores e consumidores
  metrics/ tracing/     # observabilidade
  database/             # conexão + migrations helpers
gen/go/...              # código gerado (buf/protoc) — nunca editar à mão
protos/                 # .proto fonte
migrations/             # SQL versionado
test/
  mocks/                # gerado pelo mockery
  integration/          # testes com build tag integration_test
  fixtures/
pkg/                    # só o que outro repo realmente importa (raro)
```

## Regras

- Dependência flui em uma direção: `handlers/grpcserver -> usecases -> repositories/clients`. Camadas conversam por interfaces de `internal/interfaces`.
- Domínio puro (cálculo, validação, decisão) recebe tudo por argumento e não faz I/O, não lê relógio, não usa global. Injete `clock` quando tempo afeta regra.
- `context.Context` é o primeiro parâmetro de tudo que faz I/O; nunca guardado em struct.
- Um struct principal por arquivo. Helpers do pacote em `helpers.go`.
- Ordem no arquivo: imports, consts, vars, struct, `var _ interfaces.X = (*Impl)(nil)`, `NewImpl`, métodos (ordem de uso), helpers.
- Nomes: structs são substantivos (`Order`, `UserRepository`), métodos são verbo+substantivo (`LoadUser`, `IsOrderPaid`). Bool com verbo auxiliar (`isActive`, `hasError`).
- Função pública com 3+ parâmetros relacionados ou opcionais recebe um struct de input nomeado (`CreateOrderInput`).
- Sem `init()` com trabalho, sem estado global mutável, sem `panic` para fluxo normal, `os.Exit`/`log.Fatal` só em `main`/`cmd`.

## Wiring com fx

Cada pacote expõe um `fx.Module` (em `fx.go`) que registra seus construtores. `cmd/<sub>.go` monta só os módulos que aquele processo usa. Start/stop de servidores vão em `fx.Lifecycle` hooks, nunca em goroutine solta.

```go
var Module = fx.Module("repositories",
	fx.Provide(
		fx.Annotate(NewOrderRepository, fx.As(new(interfaces.OrderRepository))),
	),
)
```

## Ao adicionar uma feature

1. Interface nova/alterada em `internal/interfaces`.
2. Implementação no pacote da camada + `var _` assertion + construtor.
3. Registrar no `fx.Module` do pacote.
4. `mockery` para regenerar mocks.
5. Teste unitário no pacote; integração em `test/integration` se cruza banco/gRPC.
