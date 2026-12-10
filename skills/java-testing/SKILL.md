---
name: java-testing
description: Testes Java/Spring Boot com JUnit 5, AssertJ, Mockito, slices do Spring (@WebMvcTest, @DataJpaTest) e Testcontainers. Use ao escrever ou corrigir testes Java, ao mudar comportamento, ou ao validar uma mudança antes de concluir.
---

# Testes Java

## Fluxo

Red-green-refactor: teste que falha primeiro, menor mudança para passar, refatore com verde. Antes de concluir: format -> lint -> testes unitários -> integração.

## Pirâmide e ferramenta por camada

| Camada | Ferramenta | Sobe Spring? |
|---|---|---|
| Domínio / service | JUnit 5 + Mockito + AssertJ | Não |
| Controller | `@WebMvcTest(XController.class)` + `MockMvc`/`MockMvcTester` + `@MockitoBean` | Parcial |
| Repository | `@DataJpaTest` + Testcontainers (Postgres real, não H2) | Parcial |
| Fluxo completo | `@SpringBootTest` + Testcontainers (`@ServiceConnection`) | Sim |

Prefira o teste mais barato que cobre o comportamento. `@SpringBootTest` é o último recurso.

## Convenções

- Classe `XTest` (unit, Surefire) e `XIT` (integração, Failsafe).
- Nome do método descreve comportamento: `shouldRejectNegativeAmount()` ou `@DisplayName`.
- Estrutura given/when/then com linha em branco entre blocos.
- AssertJ (`assertThat(x).isEqualTo(...)`, `assertThatThrownBy`) em vez de asserts do JUnit.
- Parametrizado: `@ParameterizedTest` + `@CsvSource`/`@MethodSource`.
- Mocke só fronteiras (repositories, clients). Não mocke o que você não possui nem value objects.
- `Clock.fixed(...)` para tempo. Nada de `Thread.sleep`; use Awaitility para assíncrono.
- Testcontainers: um container reutilizado por suíte (`static` + `@Container` ou `@ServiceConnection` numa config compartilhada).

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock OrderRepository repository;
    OrderService service;

    @BeforeEach
    void setUp() {
        service = new OrderService(repository, Clock.fixed(Instant.parse("2026-01-01T00:00:00Z"), ZoneOffset.UTC));
    }

    @Test
    void shouldThrowWhenOrderNotFound() {
        given(repository.findById(42L)).willReturn(Optional.empty());

        assertThatThrownBy(() -> service.get(42L))
            .isInstanceOf(OrderNotFoundException.class);
    }
}
```

## Comandos

```bash
./mvnw test                         # unit
./mvnw verify                       # unit + IT + checks
./mvnw test -Dtest=OrderServiceTest#shouldThrowWhenOrderNotFound
./gradlew test
./gradlew test --tests 'OrderServiceTest'
```

Cobertura: JaCoCo (`./mvnw verify` gera `target/site/jacoco`). Mutation testing opcional com PIT.
