# AI Systems Engineering

- **Статус:** EXPLORING
- **Категория:** AI Engineering / AI Architecture / Agentic Systems
- **Дата:** 2026-12-11

## Назначение

Инженерная программа из 35 тем о том, как превратить вероятностную модель и набор инструментов в управляемую, безопасную, наблюдаемую и экономически оправданную production-систему.

Центральный вопрос: **как AI-система понимает задачу, получает контекст, планирует действия, взаимодействует с внешними системами, сохраняет состояние, проверяет результат и безопасно работает в production?**

## Сквозной проект: Autonomous AI Software Factory

Учебный пример — платформа, которая превращает инженерную задачу в проверенное изменение репозитория:

1. Человек задаёт проблему и acceptance criteria.
2. AI manager анализирует задачу и декомпозирует её.
3. Backend проверяет пользователя, проект, права и политики.
4. Orchestrator запускает workflow и передаёт ограниченные задачи агентам.
5. Coding agent исследует репозиторий и предлагает изменения.
6. Test agent выполняет тесты и анализирует дефекты.
7. Система собирает evidence: commit SHA, CI run, отчёты, artifacts.
8. Независимый verifier проверяет фактический результат.
9. Рискованные операции требуют Human-in-the-Loop.
10. AgentOps контролирует состояние, качество, сбои и стоимость.

Это учебная архитектурная модель, а не утверждение, что полная автономность безопасна без ограничений.

## Карта материалов

| Документ | Темы |
|---|---|
| [01. Runtime и orchestration](01-runtime-and-orchestration.md) | Harness, Context Engineering, Cycle Engineering, Graph Engineering, Agentic AI, Multi-Agent Systems |
| [02. Инструменты и протоколы](02-tools-and-protocols.md) | Tool Use, Function Calling, MCP, Stateless MCP, Agent Identity, A2A |
| [03. Данные, RAG и память](03-data-rag-and-memory.md) | RAG 2.0, Vector DB, Memory Layers, Data Provenance, Synthetic Data |
| [04. Качество, безопасность и governance](04-quality-security-and-governance.md) | Evals, Guardrails, Observability, Governance, HITL, Sandboxing, Red Teaming, Evidence, Outcome Verification, Reliability, Supply Chain Security |
| [05. Модели и оптимизация](05-models-and-optimization.md) | Fine-tuning, DSPy/Prompt Optimization, Synthetic Data, Distillation, AI Gateway, Cost Optimization |
| [06. Эксплуатация](06-operations.md) | LLMOps, AgentOps, release, monitoring, incidents, SLO |

## Архитектурная модель

~~~mermaid
flowchart TD
 U[User Request] --> API[Application API]
 API --> AUTH[Identity and Policy]
 AUTH --> ORCH[Workflow Orchestrator]
 ORCH --> CTX[Context Assembly]
 CTX --> LLM[LLM / Agent]
 LLM --> ACT[Proposed Action]
 ACT --> POLICY[Policy and Risk Check]
 POLICY --> TOOL[Tool Runtime / MCP]
 TOOL --> EXT[GitLab / CI / APIs]
 EXT --> EVID[Evidence Collection]
 EVID --> VERIFY[Independent Verification]
 VERIFY --> HITL{Approval required?}
 HITL -->|Yes| HUMAN[Human Approval]
 HITL -->|No| RESULT[Result]
 HUMAN --> RESULT
 RESULT --> OBS[Logs / Traces / Metrics / Audit]
~~~

## Принципы

1. **Explicit boundaries:** разделять модель, orchestration, policy enforcement, tool runtime и внешние системы.
2. **Least privilege:** субъект получает только нужные права на ограниченный ресурс и период.
3. **Explicit state:** состояние долгого процесса хранится вне контекста модели.
4. **Controlled actions:** вызовы инструментов валидируются, авторизуются, ограничиваются и журналируются.
5. **Evidence is not outcome:** факт выполнения шага не равен доказательству достижения цели.
6. **Independent verification:** acceptance criteria проверяются отдельно от агента-исполнителя.
7. **Failure is expected:** таймауты, дублирование, частичное выполнение и отказы — штатные сценарии.
8. **Evaluation before optimization:** до изменения модели или prompt нужен baseline.
9. **Human accountability:** автоматизация не отменяет ответственности за критичные решения.
10. **Economics is architecture:** стоимость inference, инструментов, хранения и ручной проверки входит в trade-offs.

## Терминологические оговорки

RAG 2.0, Harness Engineering, Context Engineering, AgentOps и Evidence Engineering используются индустрией неодинаково и не всегда являются формальными стандартами. Здесь это инженерные концепции; конкретная реализация должна быть описана явно.

Не путать MCP с авторизацией, function calling с выполнением функции, память с историей чата, LLM-as-a-judge с объективной истиной, evidence с outcome, а multi-agent с гарантированно лучшим решением.

## Критерий освоения

Уметь спроектировать ограниченную агентную систему, описать runtime, state model, identity, permissions, tool contracts, evals, observability, security controls, failure recovery и unit economics — и аргументировать архитектурные решения.


## Стандарты и экосистема: что отслеживать

Новые стандарты и инструменты не следует добавлять в архитектуру только из-за популярности. Для каждого кандидата нужно оценивать зрелость, совместимость, модель безопасности, governance, поддержку ecosystem и стоимость миграции.

Области наблюдения:
- **Agent interoperability:** MCP, A2A и схемы передачи задач.
- **API/tool contracts:** OpenAPI, JSON Schema и версионирование интерфейсов.
- **Identity and authorization:** OAuth 2.0, OpenID Connect, workload identity, SPIFFE/SPIRE-подходы.
- **Telemetry:** OpenTelemetry и совместимые форматы traces, metrics и logs.
- **Security and supply chain:** SBOM, SLSA-подходы, artifact signing, dependency provenance.
- **Model serving and interchange:** форматы обмена моделями, runtime и inference API.
- **Evaluation and governance:** datasets, evaluation reports, model/system cards и audit records.

Для каждого стандарта фиксировать: какую проблему решает, область применимости, зрелость, security model, interoperability, vendor lock-in, operational overhead и наличие референсной реализации.
