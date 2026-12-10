---
name: java-lint
description: Formatação e análise estática Java (Spotless + google-java-format/palantir, Checkstyle, Error Prone, SpotBugs, PMD) em Maven ou Gradle. Use ao configurar qualidade de código num projeto Java, quando o build falhar por lint, ou antes de concluir uma mudança Java.
---

# Lint e formatação Java

## Stack recomendada (pegue o que o projeto já usa)

| Papel | Ferramenta | Observação |
|---|---|---|
| Formatação | **Spotless** + google-java-format (ou palantir-java-format) | Falha o build se não formatado |
| Bugs em compilação | **Error Prone** (+ NullAway para null-safety) | Pega bug real, baixo ruído |
| Bugs em bytecode | SpotBugs | Bom complemento |
| Estilo | Checkstyle | Só se o time quer regras de estilo além do formatter |
| Smells | PMD | Opcional; ruidoso sem tuning |
| Dependências | OWASP dependency-check ou `./mvnw versions:display-dependency-updates` | |

Mínimo que vale a pena: Spotless + Error Prone.

## Maven

```xml
<plugin>
  <groupId>com.diffplug.spotless</groupId>
  <artifactId>spotless-maven-plugin</artifactId>
  <configuration>
    <java>
      <googleJavaFormat/>
      <removeUnusedImports/>
    </java>
  </configuration>
  <executions><execution><goals><goal>check</goal></goals></execution></executions>
</plugin>
```

```bash
./mvnw spotless:apply      # formata
./mvnw spotless:check      # CI
./mvnw verify              # roda tudo amarrado ao ciclo
```

## Gradle (Kotlin DSL)

```kotlin
plugins { id("com.diffplug.spotless") version "<versão>" }
spotless { java { googleJavaFormat(); removeUnusedImports() } }
```

```bash
./gradlew spotlessApply
./gradlew check
```

## Regras

- Rode `spotlessApply` antes de qualquer outra checagem.
- Build vermelho por lint é defeito; não conclua com ele falhando.
- Supressão só pontual e justificada: `@SuppressWarnings("NullAway") // motivo` ou `// CHECKSTYLE:OFF` com comentário. Nunca desligue a regra global para passar.
- Não reformate arquivos que você não tocou num PR de feature (gera diff ruidoso); use `ratchetFrom("origin/main")` no Spotless para checar só o que mudou.
- Versões de plugin fixas no `pom.xml`/`build.gradle.kts`; nada de `LATEST`.
