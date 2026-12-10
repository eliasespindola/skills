---
name: go-lint
description: Lint e formatação Go com golangci-lint v2 (config estrita), gofumpt e goimports. Use ao configurar lint num projeto Go, quando o lint falhar, ou antes de concluir qualquer mudança em código Go.
---

# Lint Go

## Ferramentas

- `golangci-lint` **v2** (`version: "2"` no `.golangci.yaml`). Template pronto em [assets/golangci.yaml](assets/golangci.yaml).
- Formatação: `gofumpt` + `goimports` (via `formatters:` do golangci ou direto). `golines` opcional para linhas longas.
- YAML: `yamlfmt` + `yamllint`. Protos: `buf format` / `buf lint`.

## Comandos

Use o task runner do projeto se existir (`mise run lint`, `make lint`). Senão:

```bash
golangci-lint fmt ./...
golangci-lint run --timeout 10m ./...
go vet ./...
govulncheck ./...
```

## Filosofia da config

`default: none` e lista explícita de linters. Destaques e como corrigir sem desligar:

| Linter | O que pega | Correção certa |
|---|---|---|
| `wrapcheck` | erro de outro pacote retornado cru | `fmt.Errorf("load order %d: %w", id, err)` |
| `errorlint` | `err == X` / type assertion em erro | `errors.Is` / `errors.As` |
| `forbidigo` | `fmt.Print*`, `errors.Wrap` (pkg/errors) | logger estruturado; `fmt.Errorf` com `%w` |
| `varnamelen` | nome curto com escopo longo | nome descritivo; curtos permitidos: `ctx err id tx db i j t ok wg` |
| `testpackage` | teste no mesmo pacote | `package foo_test` |
| `thelper` / `tparallel` | helper sem `t.Helper()`, parallel inconsistente | adicionar `t.Helper()`; `t.Parallel()` no teste e nos subtestes |
| `noctx` / `bodyclose` | request HTTP sem ctx, body não fechado | `http.NewRequestWithContext`, `defer resp.Body.Close()` |
| `gochecknoglobals` | var global | injetar dependência (liberado em `cmd/` e `fx.go`) |
| `mnd` | número mágico | constante nomeada ou `time.Second * 5` |
| `nonamedreturns` / `nakedret` | retorno nomeado | retornos explícitos |
| `exhaustive` | switch sem todos os enums | cobrir todos os casos ou `default` explícito |
| `funlen` (100 linhas/50 stmts), `gocognit` (20), `cyclop` (30) | função grande | extrair funções puras |
| `wsl_v5` / `whitespace` | espaçamento | linha em branco antes de `return`/blocos, sem linha vazia no início de bloco |

## Regras

- Lint vermelho é defeito. Não termine uma tarefa com lint falhando.
- `//nolint` só com linter específico **e** explicação: `//nolint:gosec // G404: rand não-criptográfico para jitter`. O `nolintlint` reforça isso.
- Não afrouxe `.golangci.yaml` para fazer passar. Se a regra for errada para o caso, discuta antes.
- Exclusões já previstas: `_test.go` libera `dupl funlen goconst gosec noctx wrapcheck bodyclose`; `test/` libera `mnd varnamelen`; código gerado é ignorado.
- Rode `fmt` antes de `run`: metade dos avisos some.
