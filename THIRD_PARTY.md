# Skills de terceiros

Copiadas sem alteração em 10/12/2026. As licenças estão em [licenses/](licenses/); a do `skill-creator` está dentro da pasta dele.

| Skill | Origem | Commit | Licença |
|---|---|---|---|
| `systematic-debugging` | [obra/superpowers](https://github.com/obra/superpowers) | `22f0b46` | MIT |
| `verification-before-completion` | [obra/superpowers](https://github.com/obra/superpowers) | `22f0b46` | MIT |
| `code-review-and-quality` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `57d90c8` | MIT |
| `security-and-hardening` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `57d90c8` | MIT |
| `grilling`, `grill-me` | [mattpocock/skills](https://github.com/mattpocock/skills) | `1fffdf0` | MIT |
| `skill-creator` | [anthropics/skills](https://github.com/anthropics/skills) | `c82f95b` | Apache-2.0 |
| `jpa-patterns` | [decebals/claude-code-java](https://github.com/decebals/claude-code-java) | `0490434` | MIT |
| `java-code-review` | [decebals/claude-code-java](https://github.com/decebals/claude-code-java) | `0490434` | MIT |

## Observações

- `grill-me` só chama a `grilling`. As duas vão juntas.
- `systematic-debugging` cita `superpowers:test-driven-development`, que não está aqui. Nesses casos o agente usa as suas `go-testing`/`java-testing`.
- `code-review-and-quality` e `security-and-hardening` citam `performance-optimization`, `observability-and-instrumentation` e `debugging-and-error-recovery`, que também não estão aqui. São só sugestões de leitura, nada quebra.
- `skill-creator/scripts` rodam `claude -p` localmente para avaliar skills, e o `eval-viewer` sobe um servidor em `127.0.0.1`. Antes de subir, ele mata o processo que estiver usando a porta escolhida.

Para atualizar uma skill, clone o repo de origem e copie a pasta de novo, depois troque o commit nesta tabela.
