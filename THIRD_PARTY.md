# Skills de terceiros

Copiadas sem alteração em 10/12/2026. As licenças estão em [licenses/](licenses/); a do `skill-creator` está dentro da pasta dele.

| Origem | Commit | Licença | Skills |
|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | `22f0b46` | MIT | `systematic-debugging`, `verification-before-completion`, `receiving-code-review`, `writing-plans`, `executing-plans`, `subagent-driven-development` |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `57d90c8` | MIT | `code-review-and-quality`, `security-and-hardening`, `api-and-interface-design`, `observability-and-instrumentation`, `deprecation-and-migration`, `incremental-implementation`, `git-workflow-and-versioning`, `performance-optimization`, `documentation-and-adrs` |
| [mattpocock/skills](https://github.com/mattpocock/skills) | `1fffdf0` | MIT | `grilling`, `grill-me`, `diagnosing-bugs`, `handoff`, `domain-modeling` |
| [anthropics/skills](https://github.com/anthropics/skills) | `c82f95b` | Apache-2.0 | `skill-creator` |
| [decebals/claude-code-java](https://github.com/decebals/claude-code-java) | `0490434` | MIT | `jpa-patterns`, `java-code-review`, `concurrency-review`, `logging-patterns`, `java-migration`, `api-contract-review`, `maven-dependency-audit`, `performance-smell-detection`, `clean-code`, `solid-principles`, `design-patterns` |
| [wshobson/agents](https://github.com/wshobson/agents) | `31c8c6b` | MIT | `go-concurrency-patterns` |

## Dependências entre skills

- `grill-me` só chama a `grilling`. As duas vão juntas.
- `executing-plans` usa os scripts da `subagent-driven-development`. Por isso a segunda está aqui, mesmo sem ter sido escolhida.
- `handoff` e `grill-me` só rodam quando você chama (`/handoff`, `/grill-me`). O agente não as aciona sozinho.

## Referências a skills que não estão aqui

Não quebra nada; o agente só não encontra a skill citada e segue em frente.

- superpowers: `test-driven-development`, `using-git-worktrees`, `finishing-a-development-branch`, `requesting-code-review`. No lugar de TDD, o agente usa as suas `go-testing`/`java-testing`.
- addyosmani: `debugging-and-error-recovery`, `shipping-and-launch`.
- decebals: `architecture-review`.

## Sobreposições (convivem, mas saiba qual dispara)

| Tema | Skills | Diferença |
|---|---|---|
| Bug | `systematic-debugging`, `diagnosing-bugs` | As duas disparam em bug. A primeira é mais rígida (4 fases); a segunda é um loop mais curto e trata também regressão de performance. |
| Review | `code-review-and-quality`, `java-code-review`, `receiving-code-review` | Geral, específica de Java, e como reagir ao review que **você** recebe. |
| Performance | `performance-optimization`, `performance-smell-detection` | Geral (queries, profiling) e smells de código Java. |
| API | `api-and-interface-design`, `api-contract-review` | Desenhar um contrato e revisar um contrato REST existente. |
| ADR | `documentation-and-adrs`, `domain-modeling` | Ambas seguem a pasta que o projeto já usa. Num repo sem ADRs, a primeira cria em `docs/decisions/` e a segunda em `docs/adr/`. |
| Layout Java | `java-project-layout` (sua), `solid-principles`, `clean-code` | A sua define a estrutura de pacotes; as outras são princípios. A `spring-boot-patterns` do decebals, que organiza por camada, ficou de fora de propósito. |

## Scripts incluídos

Todos rodam só localmente, nada envia dados para fora.

- `skill-creator`: roda `claude -p` para avaliar skills. O `eval-viewer` sobe um servidor em `127.0.0.1` e, antes, mata o processo que estiver usando a porta escolhida.
- `executing-plans` e `subagent-driven-development`: comandos git e um diretório de trabalho em `.superpowers/sdd/` dentro do repo onde rodam, com `.gitignore` próprio.
- `systematic-debugging/find-polluter.sh`: roda `npm test` arquivo a arquivo.
- `diagnosing-bugs/scripts/hitl-loop.template.sh`: modelo de roteiro interativo para você seguir no terminal.

Para atualizar uma skill, clone o repo de origem e copie a pasta de novo, depois troque o commit nesta tabela.
