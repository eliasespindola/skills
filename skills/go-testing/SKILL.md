---
name: go-testing
description: Convenções de teste Go (testify, table tests, mockery, testes de integração com build tag, race, cobertura) e o loop red-green-refactor. Use ao escrever ou corrigir testes Go, ao mudar comportamento, ou ao validar uma mudança antes de concluir.
---

# Testes Go

## Fluxo

1. Rode o teste existente mais próximo (baseline verde).
2. Escreva o teste que mostra o bug/comportamento novo e veja **falhar**.
3. Menor mudança para passar.
4. Refatore com testes verdes.
5. Antes de concluir: format -> lint -> unit -> integração (se tocou banco/gRPC/fila).

## Unitários

- Arquivo `foo_test.go` ao lado de `foo.go`, pacote `foo_test` (caixa-preta).
- `require.*` para tudo que, se falhar, invalida o resto (`require.NoError`, `require.Len`). `assert.*` só para checagens independentes no fim.
- `t.Parallel()` no teste e em cada subteste. Helpers chamam `t.Helper()`.
- Table-driven com `name` e `t.Run(tt.name, ...)`. Builders pequenos (`newOrder(…)`) em vez de structs gigantes repetidos.
- Use `t.Context()` (Go 1.24+) em vez de `context.Background()`; `t.TempDir()`, `t.Setenv()`.
- Tempo: injete clock; nunca `time.Sleep` para sincronizar — use canais ou `require.Eventually`.

```go
func TestResolver_Resolve(t *testing.T) {
	t.Parallel()

	tests := []struct {
		name    string
		input   Input
		want    int64
		wantErr error
	}{
		{name: "static amount", input: staticInput(10), want: 10},
		{name: "negative rejected", input: staticInput(-1), wantErr: failures.ErrInvalidAmount},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel()

			got, err := NewResolver().Resolve(t.Context(), tt.input)
			if tt.wantErr != nil {
				require.ErrorIs(t, err, tt.wantErr)
				return
			}

			require.NoError(t, err)
			require.Equal(t, tt.want, got)
		})
	}
}
```

## Mocks

- `mockery` v3 gera a partir de `internal/interfaces` para `test/mocks` (template `testify`). Config em `.mockery.yaml`; nunca edite mock à mão.
- Mocke só fronteiras (repo, client, publisher). Lógica pura testa direto.
- `mocks.NewMockX(t)` já registra `AssertExpectations` no cleanup.

## Integração

- Em `test/integration/`, com `//go:build integration_test` no topo.
- Suíte testify (`suite.Suite`) com dependências reais via docker-compose ou testcontainers; seed no `SetupSuite`, IDs guardados num struct (sem IDs hardcoded).
- Focar um teste: sufixo `__FOCUS` no nome e `go test -tags=integration_test -run 'TestIntegration/.+__FOCUS' ./test/integration/...`. Remova o sufixo antes de commitar.

## Comandos

Prefira o task runner (`mise run test:unit`, `make unit`). Equivalentes diretos:

```bash
go test -short -cover ./...                                  # unit
go test -race -count=1 ./...                                 # race
go test -tags=integration_test -count=1 -timeout 20m ./test/integration/...
go test -run=^$ -bench=. ./...                               # benchmark
go test -fuzz=FuzzParse -fuzztime=30s ./internal/parser      # fuzz em parsers de entrada externa
```

Cobertura: exclua `gen/`, `test/`, `cmd/`, `main.go` do relatório.
