---
name: java-project-layout
description: Estrutura de pacotes e convenções para serviços Java/Spring Boot (package-by-feature, camadas, DTOs, config, tratamento de erro). Use ao criar um serviço Java, adicionar uma feature, controller, service ou repository, ou quando não souber onde uma classe deve morar.
---

# Layout de serviço Java / Spring Boot

## Árvore (package-by-feature)

```
src/main/java/com/exemplo/loja/
  LojaApplication.java
  config/                 # @Configuration, @ConfigurationProperties
  shared/                 # erros base, utilidades realmente transversais
    error/GlobalExceptionHandler.java   # @RestControllerAdvice -> ProblemDetail
  order/                  # uma pasta por feature
    OrderController.java
    OrderService.java
    OrderRepository.java
    Order.java                       # entidade
    dto/CreateOrderRequest.java      # records
    dto/OrderResponse.java
    OrderMapper.java
    OrderNotFoundException.java
  user/
src/main/resources/
  application.yml
  db/migration/           # Flyway V1__init.sql ...
src/test/java/...         # espelha o pacote de main
```

Agrupe por feature, não por tipo (`controllers/`, `services/`). Classes que não saem da feature ficam package-private.

## Regras

- Controller: só HTTP (validar com `@Valid`, chamar service, mapear para DTO). Sem regra de negócio.
- Service: regra de negócio e transação (`@Transactional` aqui, não no controller nem no repository).
- Repository: Spring Data / JDBC. Sem regra.
- Nunca exponha entidade JPA na API; use `record` como DTO. Mapeamento explícito (método estático ou MapStruct).
- Injeção por construtor, campos `final`. Nada de `@Autowired` em campo. Com Lombok, só `@RequiredArgsConstructor`.
- Config tipada com `@ConfigurationProperties` + `record`, validada com `@Validated`.
- Erros: exceções de domínio específicas + `@RestControllerAdvice` retornando `ProblemDetail` (RFC 9457). Nunca engula exceção; não use exceção para fluxo normal.
- `Optional` só como retorno, nunca em campo ou parâmetro. Não retorne `null` em coleção.
- Imutabilidade por padrão: `record`, `List.of`, `final`.
- Logs com SLF4J parametrizado (`log.info("order {} created", id)`), sem dados sensíveis.
- Tempo: injete `java.time.Clock`; use `Instant`/`Duration`.
- Java 21+: `record`, `sealed`, pattern matching em `switch`, virtual threads (`spring.threads.virtual.enabled=true`) quando fizer sentido.
- JPA: cuidado com N+1 (`@EntityGraph`/fetch join), `open-in-view: false`, sempre paginação em listas.

## Ao adicionar uma feature

1. Migration Flyway nova (nunca altere uma já aplicada).
2. Entidade + repository.
3. Service com teste unitário.
4. DTOs + controller + teste `@WebMvcTest`.
5. Teste de integração com Testcontainers se toca banco/fila.
