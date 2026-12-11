# 06. Эксплуатация: LLMOps, AgentOps и жизненный цикл

- **Статус:** EXPLORING
- **Темы:** LLMOps, AgentOps, release, monitoring, incident management, SLO

## 1. LLMOps

LLMOps — практики и инфраструктура для разработки, выпуска, эксплуатации и улучшения приложений с LLM.

Область:
- model/provider selection;
- prompt/configuration versioning;
- evaluation;
- inference deployment;
- latency/throughput;
- token/cost monitoring;
- safety/quality monitoring;
- rollout/rollback;
- provider migration;
- privacy controls.

LLMOps нужен не только агентам, но и RAG, классификации, extraction, summarization и другим LLM workloads.

## 2. AgentOps

AgentOps расширяет эксплуатацию до поведения агентных workflow:
- task lifecycle;
- graph/node transitions;
- planning/delegation;
- tool calls and arguments;
- state/checkpoint changes;
- retries and loops;
- approvals/escalations;
- partial completion;
- evidence records;
- verified outcomes.

LLMOps фокусируется на модели и LLM workloads: serving, quality, latency, tokens, cost, versions. AgentOps дополнительно фокусируется на агентном исполнении: что агент пытался сделать, какие tools вызвал, как менялось состояние, где возник отказ и достигнут ли проверенный результат. Это дополняющие, а не конкурирующие дисциплины.

## 3. Жизненный цикл AI-системы

~~~text
Discover use case
 -> classify risk
 -> define success criteria
 -> design architecture
 -> prepare data/context
 -> implement model/workflow
 -> evaluate offline
 -> security review
 -> staged deployment
 -> production monitoring
 -> incident response
 -> improvement and re-evaluation
 -> retirement/replacement
~~~

Для каждого этапа определить owner, artifacts, acceptance criteria и change control.

## 4. Release management

Версионировать нужно не только код:
- application release;
- model/provider revision;
- prompt version;
- graph/workflow version;
- tool schema version;
- retrieval index/embedding version;
- policy version;
- evaluation dataset/rubric.

Без этого трудно установить, какой компонент вызвал регрессию.

Стратегии rollout: shadow evaluation, canary, gradual traffic shift, A/B tests, feature flags и staged rollout by tenant/use case. Контролировать availability, quality regression, policy violations и cost.

## 5. Incident management

Типы инцидентов:
- provider outage;
- latency spike;
- model behavior regression;
- prompt injection;
- data leakage;
- credential compromise;
- runaway agent/cost spike;
- corrupted workflow state;
- stale retrieval index;
- false success;
- supply chain vulnerability.

Runbook определяет detection, severity, affected tenants/components, containment, credential revocation, fallback, workflow cancellation, evidence preservation, recovery criteria, communication и post-incident review.

Postmortem ищет системную причину. Если агент выполнил запрещённое действие, причина может быть в отсутствии проверки scope в tool runtime, а не просто в том, что «модель плохо поняла prompt».

## 6. SLO и бизнес-метрики

Техническая доступность модели не равна успеху продукта.

SLI:
- API availability;
- p95 latency;
- provider availability;
- tool execution success;
- workflow completion;
- verified outcome rate;
- policy violation rate;
- recovery time;
- cost per verified outcome.

SLO задаётся для user journey. Например, доля задач низкого риска, завершённых с проверенным результатом в пределах заданного времени, может быть полезнее, чем uptime одного model provider.

## 7. Production architecture checklist

- определены trust boundaries;
- user, agent и workload identities разделены;
- permissions минимальны и ограничены scope;
- write tools имеют idempotency strategy;
- state/checkpoints durable и versioned;
- retries bounded;
- есть timeout, cancellation, circuit breaker;
- критичные операции имеют approval gates;
- есть eval baseline и regression suite;
- traces связывают request, model, tools и outcome;
- sensitive data защищены в logs/storage;
- evidence и independent verification доступны;
- стоимость измеряется на уровне задачи;
- определены SLO, runbooks и rollback;
- models, tools и dependencies проходят supply-chain review.

## Вопросы для собеседования

1. LLMOps vs MLOps vs AgentOps?
2. Какие артефакты версионировать помимо кода?
3. Как выпускать новую модель без скрытой деградации?
4. Какие метрики важнее для agentic product?
5. Как расследовать false success?
6. Как ограничить runaway loop и cost explosion?
7. Как rollback model, prompt, graph и policy?
8. Как действовать при компрометации tool credential?
