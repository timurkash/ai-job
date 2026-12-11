# 01. Runtime и orchestration AI-систем

- **Статус:** EXPLORING
- **Темы:** Harness, Context Engineering, Cycle Engineering, Graph Engineering, Agentic AI, Multi-Agent Systems

## 1. Harness / Scaffolding Engineering

### Проблема и определение

LLM принимает контекст и генерирует вероятностный выход. Production-приложению дополнительно нужны authentication, authorization, бизнес-инварианты, state management, транзакции, timeout, retry, recovery, аудит и контроль побочных эффектов.

**Harness** — программная среда вокруг модели, управляющая её входами, выходами, состоянием, инструментами и ограничениями. **Scaffolding** — опорные структуры, инструкции и механизмы, позволяющие агенту действовать в заданных рамках. Термины пересекаются, но не всегда означают одно и то же.

### Компоненты Harness

- API layer — приём запросов, schema validation, identity.
- Application service — use cases и бизнес-правила.
- Orchestrator — шаги, ветвления, retries и переходы.
- Context manager — отбор и сборка контекста.
- Model adapter — вызов провайдера, timeout, нормализация.
- Tool runtime — выполнение разрешённых инструментов.
- Policy engine — проверка допустимости действий.
- State store — durable state и checkpoints.
- Recovery manager — retry, resume, compensation.
- Observability — logs, traces, metrics, audit.

Harness не обязан быть отдельным продуктом: это архитектурные обязанности, реализуемые, например, в FastAPI/Go, LangGraph, Temporal, PostgreSQL и Redis.

### Trust boundary

Если модель предложила создать GitLab Issue, backend проверяет инициатора, identity агента, delegation, project scope, action permission, лимиты и необходимость approval. GitLab независимо проверяет credentials и фактические permissions. Это defense in depth.

Корректный JSON не делает действие безопасным. Schema validation проверяет форму, но не бизнес-допустимость и не полномочия.

### Failure modes и trade-offs

- Слишком тонкий Harness даёт модели чрезмерные полномочия.
- Слишком тяжёлый Harness увеличивает latency и стоимость сопровождения.
- Дублированные policy rules могут рассинхронизироваться.
- Retry неидемпотентной операции может создать дубликаты.
- Проверка права до операции подвержена TOCTOU: право может измениться между проверкой и действием.

## 2. Context Engineering

Context Engineering — проектирование отбора, подготовки, структурирования и доставки информации, необходимой модели для конкретного шага. Это шире Prompt Engineering: контекст включает инструкции, историю, состояние, retrieved documents, tool outputs, ограничения и примеры.

### Состав контекста

1. System/developer instructions.
2. Task specification и acceptance criteria.
3. Repository context: AGENTS.md, структура, conventions, relevant files.
4. Conversation history — только релевантная часть.
5. Retrieved knowledge: ADR, docs, runbooks.
6. Runtime state и tool outputs.
7. Tool schemas и доступные capabilities.
8. Provenance и уровень доверия к источникам.

### Pipeline сборки

~~~text
Task
 -> classify intent
 -> resolve identity and scope
 -> retrieve relevant artifacts
 -> filter by permissions and trust
 -> rank / deduplicate
 -> fit token and latency budget
 -> assemble structured context
 -> attach provenance
 -> invoke model
~~~

Контекстное окно ограничено. Больше текста не означает лучшее качество: нерелевантные данные увеличивают cost и могут затруднить выделение важных инструкций.

Метрики: context precision/recall, provenance coverage, token count, retrieval latency, stale/conflicting context rate и downstream task success.

Недоверенный текст из Issue, web page или документа нельзя автоматически превращать в системную инструкцию: это поверхность indirect prompt injection.

## 3. Cycle Engineering

Cycle Engineering — проектирование повторяющегося управляемого цикла наблюдения, планирования, действия, проверки и коррекции.

~~~text
Observe -> Plan -> Act -> Verify -> Repair/Reflect -> Continue or Stop
~~~

Для coding agent: получить задачу → исследовать код → сформировать план → внести изменение → выполнить lint/tests → классифицировать ошибку → исправить или эскалировать → проверить acceptance criteria.

Обязательные ограничения:
- max_iterations;
- wall-clock deadline;
- token/cost budget;
- max tool calls;
- cancellation;
- stop conditions;
- circuit breaker;
- escalation route.

Различать **retry** (повтор после временного сбоя) и **repair** (изменение плана после содержательной ошибки). Authorization denied и invalid input обычно не исправляются повтором.

## 4. Graph Engineering

Graph Engineering — представление workflow как графа узлов и переходов.

- Node: функция, модель, агент или tool.
- Edge: переход управления.
- Conditional edge: выбор ветви.
- State: структурированное состояние.
- Checkpoint: сохранённое состояние.
- Interrupt: пауза, например approval.
- Subgraph: переиспользуемый фрагмент процесса.

LangGraph подходит для LLM-oriented graph с state, branching, checkpointing и HITL. Temporal ориентирован на durable execution долгих бизнес-процессов с retries и recovery. Для простого короткого процесса может хватить обычного backend кода. Выбор зависит от долговечности, state, recovery, latency и операционной сложности.

~~~mermaid
flowchart TD
 A[Receive Task] --> B[Analyze]
 B --> C{Enough context?}
 C -->|No| H[Ask Human]
 C -->|Yes| D[Plan]
 D --> E[Implement]
 E --> F[Test]
 F --> G{Pass?}
 G -->|No, budget left| E
 G -->|No| H
 G -->|Yes| I[Independent Review]
 I --> J{Risky?}
 J -->|Yes| K[Approval]
 J -->|No| L[Publish]
 K --> L
~~~

State следует разделять на business state, orchestration state, conversation, tool execution records, evidence и audit events. Он должен быть сериализуемым и версионируемым; transcript не должен быть единственным источником истины.

## 5. Agentic AI

Agentic AI — система, где модель участвует в выборе следующих шагов для достижения цели, используя контекст, инструменты и feedback среды.

Спектр агентности: prompt-response → выбор одного инструмента → многошаговый цикл → динамическое планирование → делегирование другим агентам.

Компоненты: goal, planning, context/memory, tool selection, action execution, observation, state transition, termination/escalation.

Агент оправдан, когда следующий шаг зависит от данных, обнаруживаемых во время работы, или от результата предыдущих действий. Если процесс заранее известен, deterministic workflow часто проще, дешевле и надёжнее.

Внутреннее reasoning модели не является проверяемым доказательством. Для аудита нужны наблюдаемые inputs, outputs, tool calls, policy decisions и evidence.

## 6. Multi-Agent Systems

Multi-Agent System — взаимодействие нескольких логически разделённых агентов или agent roles.

Паттерны:
- Supervisor: координатор распределяет задачи.
- Planner–Executor: planner создаёт план, executor выполняет.
- Hierarchical: несколько уровней делегирования.
- Peer collaboration: агенты обмениваются результатами.
- Critic/Reviewer: отдельный reviewer проверяет.
- Pipeline: выход одного агента становится входом другого.

Разделение оправдано, если роли требуют разных контекстов, permissions, моделей или независимых критериев. Увеличение числа агентов само по себе не повышает качество.

Риски: cost/latency, дублирование, конфликтующие решения, потеря контекста при handoff, циклическое делегирование, supervisor bottleneck и ложная независимость reviewer.

Контракт handoff должен содержать task ID, objective, scope, input references, output schema, deadline, budget, allowed tools, permissions, acceptance criteria и escalation route.

## Вопросы для собеседования

1. Чем Harness отличается от простого LLM API call?
2. Почему контекст — не только prompt?
3. Как остановить зациклившегося агента?
4. Когда выбрать LangGraph, Temporal или обычный backend?
5. Какие данные должны входить в durable state?
6. Когда multi-agent архитектура ухудшает систему?
7. Как отделить решение модели от бизнес-правил?
