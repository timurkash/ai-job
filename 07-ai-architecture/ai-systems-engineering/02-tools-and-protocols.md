# 02. Инструменты, протоколы и взаимодействие агентов

- **Статус:** EXPLORING
- **Темы:** Tool Use, Function Calling, MCP, Stateless MCP, Agent Identity, Agent-to-Agent Communication

## 1. Tool Use

Tool Use — использование AI-системой внешних функций и сервисов для получения данных или выполнения действий. Инструмент расширяет возможности модели, но создаёт поверхность риска: чтение чувствительных данных, изменение состояния, запуск кода и внешние side effects.

### Tool contract

Контракт должен описывать:
- имя и назначение;
- input JSON Schema и семантику полей;
- предусловия;
- требуемые permissions;
- побочные эффекты;
- timeout/retry;
- idempotency;
- output schema;
- error taxonomy;
- audit requirements.

Инструменты должны быть узкими. Вместо универсального execute_sql(query) безопаснее предоставлять ограниченные бизнес-операции.

Read-only не означает безопасный: чтение может раскрыть секретные данные. Write tools требуют более строгих authorization, scope, idempotency, approval, audit и postcondition verification.

Tool runtime проверяет allowlist, валидирует аргументы, применяет policy/rate limits, получает scoped credential, вызывает сервис, нормализует результат и сохраняет execution record.

## 2. Function Calling

Function Calling — интерфейс, при котором модель возвращает структурированное предложение вызвать функцию.

Цикл:
1. приложение передаёт модели описания функций и схемы;
2. модель выбирает функцию и формирует аргументы;
3. приложение получает tool call;
4. приложение валидирует и авторизует его;
5. приложение само выполняет функцию;
6. результат возвращается модели.

**Function calling не означает, что модель сама исполнила функцию.** Она сформировала запрос на действие. JSON Schema проверяет форму аргументов, но не бизнес-правила и не право доступа.

## 3. MCP — Model Context Protocol

MCP стандартизирует взаимодействие AI-приложений с внешними источниками данных и инструментами.

Роли:
- Host — AI-приложение, управляющее сессией и подключениями.
- Client — компонент host, поддерживающий protocol connection.
- Server — предоставляет capabilities.

Основные capabilities:
- Tools — вызываемые операции;
- Resources — доступные данные и контекст;
- Prompts — шаблоны взаимодействия.

MCP не определяет автоматически всю application-level authorization. Наличие MCP server не означает, что вызов допустим.

### Авторизация

Различать:
- authentication пользователя;
- authentication агента/workload;
- application authorization;
- authorization на стороне целевого ресурса;
- delegation — право агента действовать в пределах полномочий пользователя.

Для создания GitLab Issue backend проверяет application policy и delegation, а GitLab независимо проверяет credential и права на проект. MCP server может иметь собственные проверки, но не заменяет policy layer.

## 4. Stateless MCP

Stateless MCP — подход, при котором сервер не полагается на локальное долговременное состояние между независимыми запросами, насколько это допускает выбранная реализация и transport.

Это не означает, что вся система stateless. Состояние может храниться в host, backend, database или workflow engine.

Преимущества: горизонтальное масштабирование, простое восстановление экземпляров, меньше sticky-session зависимостей, легче контейнеризация.

Ограничения: долгие операции требуют внешнего orchestration/state store; отдельно нужны correlation IDs, idempotency, replay handling и безопасный security context.

**Stateless server ≠ stateless business process.** Агентная задача может длиться часами и иметь checkpoints, хотя каждый MCP request обрабатывается независимо.

## 5. Agent Identity

Agent Identity — идентичность конкретного агента или workload, позволяющая отличить его от пользователя и других сервисов.

Три субъекта:
1. Human principal — пользователь, инициировавший задачу.
2. Agent principal — логическая роль, например code-review-agent.
3. Workload/service identity — техническая идентичность процесса, предъявляющего credential внешнему API.

Authentication отвечает «кто ты?», authorization — «что тебе разрешено делать с этим ресурсом?». Идентифицированный агент не становится автоматически уполномоченным.

### Delegation и least privilege

Delegation должна определять инициатора, разрешённые действия, ресурсы, срок, возможность дальнейшей передачи и отзыв полномочий.

Предпочтительны short-lived scoped credentials, отдельные identities и явная модель delegation вместо одного общего широкопривилегированного токена.

Capability можно описать как субъект + действие + ресурс + условия + срок. Например: create_issue только в project-A, без merge и изменения repository settings.

## 6. Agent-to-Agent Communication (A2A)

A2A — взаимодействие самостоятельных агентов, которые могут иметь разные runtime, владельцев, capabilities и контексты.

Handoff contract:
- task/correlation ID;
- sender/recipient identity;
- objective и scope;
- input artifact references;
- expected output schema;
- acceptance criteria;
- deadline и budget;
- permission boundaries;
- status, cancellation и escalation.

Упрощённо MCP чаще стандартизирует подключение AI-приложения к tools/context, A2A — координацию взаимодействия между агентами. Это разные уровни, которые могут использоваться совместно.

Ответ другого агента — недоверенный внешний результат. Нужны schema validation, authentication, authorization, timeout, retries, deduplication, cancellation и audit.

## 7. Пример: создание GitLab Issue

~~~mermaid
sequenceDiagram
 participant U as Human
 participant B as Backend/Harness
 participant A as Agent
 participant P as Policy Engine
 participant M as MCP Server
 participant G as GitLab
 U->>B: Request
 B->>B: Authenticate user
 B->>A: Bounded task
 A->>B: Proposed tool call
 B->>P: Check delegation, scope, risk
 P-->>B: Allow / deny / approval
 B->>M: Authorized request
 M->>G: API call with scoped credential
 G-->>M: Resource result
 M-->>B: Normalized result
 B->>B: Audit + verify postcondition
 B-->>U: Outcome
~~~

## Вопросы для собеседования

1. Tool Use vs Function Calling?
2. Кто фактически исполняет функцию?
3. Что MCP решает и чего не решает?
4. Почему Stateless MCP не означает отсутствие состояния?
5. Чем Agent Identity отличается от User Identity?
6. Как реализовать delegation и least privilege?
7. MCP vs A2A?
8. Почему общий токен для всех агентов опасен?
