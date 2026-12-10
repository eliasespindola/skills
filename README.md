# minhas-skills

Skills pessoais no formato aberto **Agent Skills** (`<nome>/SKILL.md` com frontmatter `name` + `description`). O mesmo arquivo funciona no Claude Code e no Cursor.

## Skills

### Minhas

| Skill | O que faz |
|---|---|
| [go-project-layout](skills/go-project-layout/SKILL.md) | Onde cada pacote mora, camadas, fx |
| [go-lint](skills/go-lint/SKILL.md) + [golangci.yaml](skills/go-lint/assets/golangci.yaml) | golangci v2 estrito e como corrigir cada linter |
| [go-testing](skills/go-testing/SKILL.md) | testify, table tests, mockery, integração com build tag |
| [java-project-layout](skills/java-project-layout/SKILL.md) | Spring Boot package-by-feature |
| [java-testing](skills/java-testing/SKILL.md) | JUnit 5, AssertJ, Mockito, Testcontainers |
| [java-lint](skills/java-lint/SKILL.md) | Spotless, Error Prone, Checkstyle |

### Da comunidade (origem e licença em [THIRD_PARTY.md](THIRD_PARTY.md))

Dependências entre elas e sobreposições também estão no THIRD_PARTY.md.

**Planejar e decidir**

| Skill | O que faz |
|---|---|
| [grilling](skills/grilling/SKILL.md) + [grill-me](skills/grill-me/SKILL.md) | Interrogatório do seu plano antes de codar (`/grill-me`) |
| [writing-plans](skills/writing-plans/SKILL.md) | Plano detalhado a partir de uma spec, antes de tocar no código |
| [executing-plans](skills/executing-plans/SKILL.md) + [subagent-driven-development](skills/subagent-driven-development/SKILL.md) | Executa o plano tarefa a tarefa, com teste e registro de cada uma |
| [incremental-implementation](skills/incremental-implementation/SKILL.md) | Entrega em fatias pequenas e verificáveis |
| [domain-modeling](skills/domain-modeling/SKILL.md) | GLOSSARY.md e ADRs do domínio |
| [documentation-and-adrs](skills/documentation-and-adrs/SKILL.md) | ADRs e doc que não fica desatualizada |
| [handoff](skills/handoff/SKILL.md) | Resume a conversa para outro agente continuar (`/handoff`) |

**Qualidade, review e bugs**

| Skill | O que faz |
|---|---|
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | Causa raiz antes de qualquer correção |
| [diagnosing-bugs](skills/diagnosing-bugs/SKILL.md) | Loop curto de diagnóstico, inclui regressão de performance |
| [verification-before-completion](skills/verification-before-completion/SKILL.md) | Só diz "passou" depois de rodar e ler a saída |
| [code-review-and-quality](skills/code-review-and-quality/SKILL.md) | Review em vários eixos antes do merge |
| [receiving-code-review](skills/receiving-code-review/SKILL.md) | Verifica o review recebido antes de aceitar |
| [security-and-hardening](skills/security-and-hardening/SKILL.md) | OWASP aplicado a handlers, auth e integrações |
| [git-workflow-and-versioning](skills/git-workflow-and-versioning/SKILL.md) | Commits atômicos, branches, PRs |
| [skill-creator](skills/skill-creator/SKILL.md) | Cria, melhora e avalia skills |

**Arquitetura, API e produção**

| Skill | O que faz |
|---|---|
| [api-and-interface-design](skills/api-and-interface-design/SKILL.md) | Contratos estáveis e fronteiras de módulo |
| [observability-and-instrumentation](skills/observability-and-instrumentation/SKILL.md) | Logs, métricas, tracing, alertas |
| [deprecation-and-migration](skills/deprecation-and-migration/SKILL.md) | Remover APIs e migrar schema sem downtime |
| [performance-optimization](skills/performance-optimization/SKILL.md) | N+1, queries, profiling |

**Go**

| Skill | O que faz |
|---|---|
| [go-concurrency-patterns](skills/go-concurrency-patterns/SKILL.md) | Worker pool, pipeline, errgroup, graceful shutdown |

**Java**

| Skill | O que faz |
|---|---|
| [java-code-review](skills/java-code-review/SKILL.md) | Checklist de review Java |
| [jpa-patterns](skills/jpa-patterns/SKILL.md) | N+1, lazy loading, transações em JPA/Hibernate |
| [concurrency-review](skills/concurrency-review/SKILL.md) | Thread safety, virtual threads, `CompletableFuture` |
| [logging-patterns](skills/logging-patterns/SKILL.md) | SLF4J, JSON estruturado, MDC |
| [java-migration](skills/java-migration/SKILL.md) | Upgrade 8→11→17→21→25 |
| [api-contract-review](skills/api-contract-review/SKILL.md) | Revisão de contratos REST |
| [maven-dependency-audit](skills/maven-dependency-audit/SKILL.md) | Dependências desatualizadas, vulneráveis, em conflito |
| [performance-smell-detection](skills/performance-smell-detection/SKILL.md) | Smells de performance em streams, coleções, boxing |
| [clean-code](skills/clean-code/SKILL.md) | DRY, KISS, YAGNI, nomes, funções |
| [solid-principles](skills/solid-principles/SKILL.md) | SOLID com exemplos Java |
| [design-patterns](skills/design-patterns/SKILL.md) | Factory, Builder, Strategy etc. em Java |

As skills Go não citam nada interno da empresa (NSF, módulos privados). Se quiser isso, coloque no `.claude/`/`.cursor/` do repo da empresa, não aqui.

## Instalar

Global (vale para todos os projetos), com symlink para editar num lugar só:

```bash
mkdir -p ~/.claude/skills ~/.cursor/skills
for s in skills/*/; do n=$(basename "$s"); ln -sfn "$PWD/$s" ~/.claude/skills/$n; ln -sfn "$PWD/$s" ~/.cursor/skills/$n; done
```

Por projeto: copie a pasta para `<repo>/.claude/skills/` ou `<repo>/.cursor/skills/` (o Cursor também lê `.agents/skills/`).

## Skills da comunidade

Veja [CURADORIA.md](CURADORIA.md): repo a repo, skill a skill, com o que instalar, o que ler e o que pular.
