# 04. Качество, безопасность и governance

- **Статус:** EXPLORING
- **Темы:** Evals, Guardrails, Observability, AI Governance, Agent Identity, HITL, Sandboxing, Red Teaming, Evidence Engineering, Outcome Verification, Agent Reliability Engineering, AI Supply Chain Security

## 1. Evals

Evals — систематическая оценка поведения AI-компонента или системы на наборе сценариев и критериев. В отличие от unit tests, AI output может быть вариативным, поэтому используются datasets, rubrics, model graders, deterministic checks и статистика.

Уровни:
- Component eval — prompt, retriever, classifier, tool selector.
- Workflow eval — граф и переходы.
- Agent eval — достижение цели с инструментами.
- System eval — end-to-end с API, permissions и внешними системами.
- Production eval — реальное качество и drift.

Метрики: task success, exact match/F1, Recall@k, MRR, nDCG, groundedness, citation correctness, tool selection, schema validity, policy violation rate, latency, cost, escalation и recovery.

Один aggregate score скрывает критические провалы. Метрики сегментируются по use case, risk, language, tenant и model version.

### LLM-as-a-Judge

LLM judge полезен для rubric-based оценки, но сам ошибается и может иметь bias. Нужны human-labelled calibration set, blind pairwise comparison, agreement analysis, deterministic checks и контроль judge drift. Он не должен быть единственным источником истины.

## 2. Guardrails

Guardrails ограничивают входы, контекст, выходы и действия:
- input/schema validation;
- untrusted content handling;
- prompt injection controls;
- output validation;
- content/policy checks;
- tool allowlists;
- authorization/scope;
- rate and budget limits;
- approval gates;
- postcondition checks.

Защита строится defense in depth. Prompt injection detector может пропустить атаку, поэтому tool runtime всё равно обязан проверять permissions и ограничивать последствия.

Fail-open vs fail-closed зависит от риска. Для критичной write operation недоступность policy service обычно должна приводить к отказу или ручному режиму.

## 3. Observability

Observability позволяет понять состояние системы по внешним сигналам:
- Logs — события.
- Metrics — агрегированные измерения.
- Traces — причинно-временная цепочка.

Agent trace должен связывать request, workflow run, graph nodes, model calls, tool calls, retries, approvals и outcome.

AI/Agent metrics: provider latency, tokens, cost/task, tool success, retries/loops, context size, retrieval quality, policy denials, escalation, completion и verification failure.

Не логировать бездумно prompts, secrets и PII. Нужны redaction, retention, access control и data minimization.

## 4. AI Governance

AI Governance — правила, роли, процессы и технические контроли, определяющие, где, кем и на каких условиях AI может применяться.

Состав:
- inventory models, agents and AI use cases;
- risk classification;
- ownership/accountability;
- approved use cases;
- data/access policies;
- provider/model approval;
- human oversight;
- evaluation/monitoring requirements;
- incident reporting;
- change management;
- retention/audit;
- decommissioning.

Governance не должен оставаться только документом. Там, где возможно, правила реализуются как policy-as-code.

Policy decision может учитывать principal, action, resource, conditions и decision: allow/deny/require approval. Решение и rationale записываются в audit trail.

## 5. Agent Identity и access control

Identity и permissions — security architecture, не prompt configuration.

Принципы:
- отдельная workload/agent identity;
- least privilege;
- short-lived credentials;
- resource/action scope;
- explicit delegation;
- revocation;
- separation of duties;
- audit attribution.

Общий токен с широкими правами увеличивает blast radius и мешает определить конкретного исполнителя.

## 6. Human-in-the-Loop

HITL — участие человека в критических этапах: уточнение, approval, review, конфликт или решение с высоким риском.

Различать:
- Human-in-the-loop — процесс ждёт решения человека.
- Human-on-the-loop — человек наблюдает и может вмешаться.
- Human-in-command — человек задаёт цели и границы.

Approval request должен показывать инициатора, действие, ресурс, последствия, риск, evidence, rationale, срок и approver. Approval привязывается к точному payload/version; изменение payload требует нового подтверждения.

## 7. AI Sandboxing

Sandboxing изолирует выполнение агента от чувствительных ресурсов:
- containers или VM/microVM;
- filesystem allowlist;
- read-only mounts;
- restricted network egress;
- CPU/memory/process/time limits;
- ephemeral workspace;
- non-root execution;
- secret broker вместо прямого доступа к секретам.

Контейнер не является абсолютной границей: важны kernel, capabilities, mounts, runtime и network policy.

Coding agent может получить временную рабочую копию репозитория, ограниченную файловую систему и контролируемый доступ к package registries, но не production credentials.

## 8. AI Red Teaming

Red Teaming — целенаправленная проверка устойчивости AI-системы к атакам и злоупотреблениям.

Сценарии: direct/indirect prompt injection, data exfiltration, tool misuse, privilege escalation, insecure output handling, memory poisoning, cross-tenant leakage, cost exhaustion, unsafe code execution и policy bypass.

Методика: threat model → assets/trust boundaries → attack scenarios → controlled execution → evidence → impact assessment → mitigation → regression tests.

Red teaming не доказывает абсолютную безопасность; он выявляет конкретные классы слабостей.

## 9. Evidence Engineering

Evidence Engineering — проектирование сбора, хранения и связывания проверяемых свидетельств того, что действия и проверки действительно имели место.

Примеры: task ID, actor identity, commit SHA, PR URL, CI run/status, test report, artifact checksum, deployment version, approval record, timestamp, trace/log reference.

Evidence должно иметь provenance, integrity, timestamp, связь с task/actor, access control, retention и при необходимости tamper-evident storage.

Нужно указывать, какое конкретно утверждение подтверждает каждый артефакт.

## 10. Outcome Verification

Outcome Verification — независимая проверка, что требуемое изменение или бизнес-результат достигнут.

Пример:
- Evidence: CI зелёный, commit существует, Issue закрыт.
- Outcome: дефект действительно исправлен, acceptance criteria выполнены, регрессии отсутствуют.

Evidence выполнения операции не доказывает outcome.

Для каждого acceptance criterion определить observable postcondition, метод проверки, источник истины, допустимые значения и handling неопределённости. Для критичных сценариев нельзя полагаться только на self-report агента-исполнителя.

## 11. Agent Reliability Engineering

Agent Reliability Engineering применяет практики надёжности к вероятностным агентам, внешним инструментам и долгим workflow.

Классы отказов: provider outage, timeout/rate limit, malformed output, tool failure, stale context, permission denied, corrupted state, duplicate execution, infinite loop, plausible wrong answer, partial completion, false success.

Паттерны:
- bounded retries + exponential backoff/jitter;
- idempotency keys;
- circuit breakers;
- deadlines/cancellation;
- checkpoints/durable execution;
- compensation/saga;
- dead-letter queue;
- fallback/manual path;
- independent verification;
- graceful degradation.

Retry подходит для временных сбоев, но не для invalid input или authorization denial.

SLI: verified task success, tool availability, p95/p99 latency, policy violation rate, recovery success, escalation rate, cost per verified outcome. Важно считать не долю ответов агента, а долю задач с проверенным результатом.

## 12. AI Supply Chain Security

Защищать нужно не только код, но и:
- model weights/repositories;
- datasets;
- embedding/reranking models;
- prompts and agent instructions;
- MCP servers/tool packages;
- dependencies;
- container images;
- plugins/extensions;
- eval datasets;
- CI/CD workflows.

Практики: pin versions/hashes, verify signatures/provenance, dependency scanning, SBOM, trusted registries, license review, artifact access control, reproducible builds, secrets scanning, change approval и vulnerability response.

Популярность публичного пакета или MCP server не является доказательством безопасности.

## 13. Связь между темами

~~~mermaid
flowchart TD
 GOV[Governance and Risk] --> ID[Identity and Authorization]
 ID --> HITL[Human Approval]
 ID --> SANDBOX[Sandbox and Tool Limits]
 SANDBOX --> EXEC[Controlled Execution]
 EXEC --> OBS[Observability]
 EXEC --> EVID[Evidence]
 EVID --> VERIFY[Outcome Verification]
 VERIFY --> EVAL[Evals and Reliability]
 RED[Red Teaming] --> GOV
 SUPPLY[Supply Chain Security] --> EXEC
~~~

## Вопросы для собеседования

1. Evals vs unit/integration tests?
2. Почему LLM judge не объективная истина?
3. Как строить defense in depth против prompt injection?
4. Что записывать в agent trace?
5. Как перевести governance в исполняемые политики?
6. Как approval привязать к конкретному действию?
7. Почему контейнер не гарантирует полную изоляцию?
8. Evidence Engineering vs Outcome Verification?
9. Как измерять надёжность агента?
10. Что входит в AI supply chain?
