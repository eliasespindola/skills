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

| Skill | O que faz |
|---|---|
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | Causa raiz antes de qualquer correção |
| [verification-before-completion](skills/verification-before-completion/SKILL.md) | Só diz "passou" depois de rodar e ler a saída |
| [code-review-and-quality](skills/code-review-and-quality/SKILL.md) | Review em vários eixos antes do merge |
| [security-and-hardening](skills/security-and-hardening/SKILL.md) | OWASP aplicado a handlers, auth e integrações |
| [grilling](skills/grilling/SKILL.md) + [grill-me](skills/grill-me/SKILL.md) | Interrogatório do seu plano antes de codar |
| [skill-creator](skills/skill-creator/SKILL.md) | Cria, melhora e avalia skills |
| [jpa-patterns](skills/jpa-patterns/SKILL.md) | N+1, lazy loading, transações em JPA/Hibernate |
| [java-code-review](skills/java-code-review/SKILL.md) | Checklist de review Java |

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
