# Curadoria de skills da comunidade

Li os repositórios em 10/12/2026: lista de skills, `description` de cada uma e o corpo das principais. Os números de estrelas vêm da API do GitHub. A ideia é ler na ordem abaixo e marcar o que entra.

Legenda: **⭐ instalar**, vale para quase todo projeto · **👀 ler e decidir**, depende do seu fluxo · **⏭ pular**, fora do seu stack ou redundante.

---

## 1. obra/superpowers: metodologia de desenvolvimento
[github.com/obra/superpowers](https://github.com/obra/superpowers) · 335k★ · MIT · ativo (commit hoje)

As skills são escritas como "leis" ("NO FIXES WITHOUT ROOT CAUSE FIRST"), no tom de quem já viu o agente errar muito. É o repo mais citado nas listas de 2026.

| | Skill | O que faz |
|---|---|---|
| [x] ⭐ | `systematic-debugging` | 4 fases: investigar a causa raiz, depois hipótese, só então corrigir. Proíbe chute. |
| [x] ⭐ | `verification-before-completion` | O agente só diz "passou" ou "corrigi" depois de rodar o comando e ler a saída. Curta (120 linhas) e resolve um problema real. |
| [ ] ⭐ | `test-driven-development` | Red-green-refactor rígido. Sobrepõe as suas `go-testing`/`java-testing`; escolha uma das duas fontes para o fluxo. |
| [ ] 👀 | `receiving-code-review` | Ao receber review, verificar tecnicamente antes de aceitar (nada de "você tem razão!" automático). |
| [ ] 👀 | `writing-plans` + `executing-plans` | Escreve um plano antes de codar e depois executa passo a passo. Bom para tarefas grandes. |
| [ ] 👀 | `brainstorming` | Diálogo antes de criar algo novo. Vem com scripts (servidor local): leia antes. |
| [ ] 👀 | `writing-skills` | Como escrever skills boas. Útil para o seu repo. |
| [ ] ⏭ | `using-superpowers` | Força o agente a checar skills antes de **qualquer** resposta. Invasiva; só faz sentido se adotar o pacote inteiro. |
| [ ] ⏭ | `subagent-driven-development`, `dispatching-parallel-agents`, `using-git-worktrees`, `finishing-a-development-branch`, `diagnosing-superpowers` | Orquestração do próprio framework. Só se adotar tudo. |

**Cuidado:** as skills se referenciam entre si. Pegar uma solta funciona, mas às vezes ela aponta para outra que você não instalou.

---

## 2. addyosmani/agent-skills: engenharia de produção
[github.com/addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) · 124k★ · MIT · ativo

26 skills longas (200–400 linhas), bem organizadas, com tom de checklist sênior. Melhor que o superpowers para os temas "de produção".

| | Skill | O que faz |
|---|---|---|
| [x] ⭐ | `code-review-and-quality` | Review em vários eixos: correção, legibilidade, segurança, performance. Serve para revisar o seu código ou o do agente. |
| [x] ⭐ | `security-and-hardening` | OWASP Top 10 aplicado a handlers, auth e integrações. |
| [ ] 👀 | `api-and-interface-design` | Contratos estáveis e fronteiras de módulo. Bom para gRPC/REST. |
| [ ] 👀 | `observability-and-instrumentation` | Logs, métricas, tracing, alertas. Combina com serviços que já usam Prometheus/OTel. |
| [ ] 👀 | `deprecation-and-migration` | Inclui migração de schema sem downtime (expand/contract). |
| [ ] 👀 | `incremental-implementation` | Entregar em fatias pequenas e verificáveis, com feature flag. |
| [ ] 👀 | `code-simplification` | Refatorar para clareza sem mudar comportamento. |
| [ ] 👀 | `git-workflow-and-versioning` | Commits atômicos, separar um working tree bagunçado em commits limpos. |
| [ ] 👀 | `performance-optimization` | N+1, queries, profiling. Parte frontend é ruído para você. |
| [ ] 👀 | `documentation-and-adrs` | ADRs e detecção de doc desatualizada. |
| [ ] ⏭ | `debugging-and-error-recovery`, `test-driven-development` | Redundantes se pegar as do superpowers (escolha uma fonte). |
| [ ] ⏭ | `frontend-ui-engineering`, `accessibility-engineering`, `browser-testing-with-devtools` | Frontend. |
| [ ] ⏭ | `idea-refine`, `interview-me`, `doubt-driven-development`, `spec-driven-development`, `constraint-driven-development`, `context-engineering`, `shipping-and-launch`, `ci-cd-and-automation`, `planning-and-task-breakdown`, `source-driven-development` | Processo/produto. Leia por curiosidade; o seu time já usa OpenSpec para specs. |

---

## 3. mattpocock/skills: fluxo de trabalho com IA
[github.com/mattpocock/skills](https://github.com/mattpocock/skills) · 344k★ · MIT · ativo

40 skills, a maioria curta (7–140 linhas) e bem opinativa. Muitas dependem de `setup-matt-pocock-skills` (issue tracker, labels). Parte é específica de TypeScript ou dos cursos dele.

| | Skill | O que faz |
|---|---|---|
| [x] ⭐ | `grill-me` / `grilling` | O agente te interroga sem dó sobre um plano antes de você codar. 30 linhas, muito útil. |
| [ ] 👀 | `diagnosing-bugs` | Loop de diagnóstico para bug difícil e regressão de performance. Alternativa enxuta ao `systematic-debugging`. |
| [ ] 👀 | `codebase-design` + `improve-codebase-architecture` | Vocabulário de "deep modules" (Ousterhout). O segundo gera um relatório HTML de onde aprofundar módulos. |
| [ ] 👀 | `pr` | Como escrever o corpo de um PR. |
| [ ] 👀 | `handoff` | Compacta a conversa num documento para outro agente continuar. |
| [ ] 👀 | `git-guardrails-claude-code` | Configura hooks do Claude Code que bloqueiam `push`, `reset --hard`, `clean`, `branch -D`. Boa rede de segurança. |
| [ ] 👀 | `domain-modeling` | GLOSSARY.md + ADR. |
| [ ] ⏭ | `to-spec`, `to-tickets`, `triage`, `wayfinder`, `implement*` | Precisam do setup de issue tracker dele. |
| [ ] ⏭ | `setup-ts-deep-modules`, `migrate-to-shoehorn`, `setup-pre-commit` (Husky), `scaffold-exercises`, `writing-*`, `perfect-docs`, `teach` | TypeScript, cursos ou escrita. |

---

## 4. anthropics/skills: oficiais da Anthropic
[github.com/anthropics/skills](https://github.com/anthropics/skills) · 206k★ · ativo

Foco em documentos e design, pouco de backend.

| | Skill | O que faz |
|---|---|---|
| [x] ⭐ | `skill-creator` | Cria e melhora skills e roda evals nelas. A melhor ferramenta para manter o seu repo. |
| [ ] 👀 | `mcp-builder` | Guia para criar servidores MCP, se um dia for integrar APIs internas. |
| [ ] 👀 | `doc-coauthoring` | Fluxo para escrever spec, proposta ou design doc junto com o agente. |
| [ ] ⏭ | `docx`, `pdf`, `pptx`, `xlsx`, `frontend-design`, `canvas-design`, `algorithmic-art`, `theme-factory`, `brand-guidelines`, `slack-gif-creator`, `web-artifacts-builder`, `webapp-testing`, `internal-comms` | Documentos/design. Úteis fora do código. |

---

## 5. Go

Não achei nenhum repo de skills Go com a qualidade dos acima. O que existe:

| | Skill | Onde | Nota |
|---|---|---|---|
| [ ] 👀 | `go-concurrency-patterns` | [wshobson/agents](https://github.com/wshobson/agents/tree/main/plugins/systems-programming/skills/go-concurrency-patterns) | 107 linhas: worker pool, pipeline, errgroup, graceful shutdown. Correto, mas básico; complementa a sua `go-project-layout`. |

As suas 3 skills Go (`go-project-layout`, `go-lint`, `go-testing`) já cobrem mais que isso. Vale também ler o [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md) e o [100 Go Mistakes](https://100go.co), que os seus repos da empresa já citam.

---

## 6. Java

| | Repo / Skill | Nota |
|---|---|---|
| | **[decebals/claude-code-java](https://github.com/decebals/claude-code-java)** · 783★ · MIT | 18 skills longas (240–740 linhas), focadas em **review**. O melhor achado para Java. |
| [x] ⭐ | `jpa-patterns` | N+1, lazy loading, `LazyInitializationException`, transações. Muito bom. |
| [x] ⭐ | `java-code-review` | Checklist: null safety, exceções, concorrência, performance. |
| [ ] 👀 | `concurrency-review` | Thread safety, virtual threads, `CompletableFuture`, `@Async`. |
| [ ] 👀 | `logging-patterns` | SLF4J, JSON estruturado, MDC para trace. |
| [ ] 👀 | `security-audit` | OWASP em Spring/Quarkus/Jakarta. |
| [ ] 👀 | `java-migration` | Upgrade 8→11→17→21→25. |
| [ ] 👀 | `api-contract-review`, `maven-dependency-audit`, `performance-smell-detection` | Úteis em momentos específicos. |
| [ ] ⚠️ | `spring-boot-patterns` | Organiza por camada (`controller/`, `service/impl/ServiceImpl`) e conflita com a sua `java-project-layout`, que organiza por feature. Não instale as duas: escolha uma. |
| [ ] ⏭ | `clean-code`, `solid-principles`, `design-patterns` | Conteúdo de livro (500–740 linhas cada): gasta contexto ensinando o que o modelo já sabe. |
| [ ] ⏭ | `git-commit`, `changelog-generator`, `issue-triage` | Genéricas, não precisam ser "Java". |
| | **[jdubois/dr-jskill](https://github.com/jdubois/dr-jskill)** · 351★ · Apache-2.0 | Uma skill só, para **criar** apps Spring Boot no estilo do criador do JHipster. 👀 Leia se for começar um projeto do zero. |
| | **[jabrena/plinth](https://github.com/jabrena/plinth)** (antigo `cursor-rules-java`) · 469★ · Apache-2.0 | Virou um "toolkit" com comandos, agentes e MCP. Pesado; ⏭ por enquanto. |

---

## 7. Hooks de segurança (não são skills, mas valem)

| | O que | Onde |
|---|---|---|
| [ ] 👀 | Bloquear `git push`/`reset --hard` do agente | `mattpocock/skills` → `git-guardrails-claude-code` |
| [ ] 👀 | Impedir `--no-verify` (pular pre-commit) | `wshobson/agents` → `block-no-verify-hook` |

---

## Minha seleção enxuta (se quiser só 8)

1. `superpowers/systematic-debugging`
2. `superpowers/verification-before-completion`
3. `addyosmani/code-review-and-quality`
4. `addyosmani/security-and-hardening`
5. `mattpocock/grill-me`
6. `anthropics/skill-creator`
7. `decebals/jpa-patterns`
8. `decebals/java-code-review`

Mais as suas 6. Cada skill instalada carrega o `description` em toda sessão, então menos skills e mais certeiras funciona melhor que 50.

## Como trazer uma skill para o seu repo

```bash
git clone --depth 1 https://github.com/obra/superpowers /tmp/superpowers
cp -r /tmp/superpowers/skills/systematic-debugging skills/
```

Mantenha o `LICENSE` (todas acima são MIT ou Apache-2.0, ambas permitem copiar com atribuição) e anote a origem num comentário no topo do SKILL.md. Leia qualquer script que venha junto (`.sh`, `.js`) antes de usar: o `brainstorming` e o `systematic-debugging` do superpowers trazem scripts.
