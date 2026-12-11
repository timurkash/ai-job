# 05. Модели, адаптация и оптимизация

- **Статус:** EXPLORING
- **Темы:** Fine-tuning, Prompt Optimization / DSPy, Synthetic Data, Distillation, AI Gateway, Cost Optimization

## 1. Fine-tuning

Fine-tuning — дополнительное обучение pretrained model на специализированных данных для изменения поведения или адаптации к задаче.

Оправдан, когда нужен устойчивый формат/стиль, повторяющийся специализированный task distribution, а prompt/context уже оптимизированы, но качество недостаточно; либо нужна меньшая специализированная модель.

Fine-tuning не является универсальным способом добавить актуальные знания. Для часто меняющихся фактов и документов чаще подходит RAG или обращение к источнику.

Подходы:
- Full fine-tuning — обновляются все или почти все параметры.
- PEFT — обучается небольшая часть/добавочные параметры.
- LoRA — низкоранговые обучаемые матрицы снижают число trainable parameters.
- QLoRA — quantized base model плюс LoRA для снижения memory footprint.

Pipeline: определить target behavior/baseline → собрать и очистить data → проверить privacy/rights → split без leakage → выбрать base model/method → train → holdout/regression eval → сравнить quality/latency/cost → version artifacts → staged deployment и rollback.

Риски: overfitting, catastrophic forgetting, leakage, bias, distribution mismatch, лицензии и несовместимость model/tokenizer revisions.

## 2. Prompt Optimization и DSPy

Prompt Optimization — систематическое улучшение инструкций, примеров и структуры входа по измеряемому результату, а не случайное редактирование prompt после одного неудачного примера.

DSPy — framework/подход, где AI-программы описываются через signatures/modules и оптимизируются с использованием metric и optimizers. Разработчик задаёт задачу, структуру и критерий качества; оптимизатор подбирает инструкции/демонстрации в рамках выбранного метода.

Процесс:
1. input/output contract;
2. representative dataset;
3. baseline;
4. evaluator/metric;
5. optimizer;
6. optimize on train/dev;
7. protected holdout;
8. compare quality, cost, latency;
9. version prompt/program and eval results.

Риски: overfitting eval, reward hacking, рост длины/стоимости prompt, деградация отдельных сегментов и зависимость от конкретной модели. Prompt/program version — deployable artifact.

## 3. Synthetic Data

Synthetic data может расширять training data и test coverage. Разделять generated training examples, adversarial cases, human-verified evaluation cases, protected holdout и privacy-safe production feedback.

Риски: self-reinforcing errors, synthetic distribution mismatch, mode collapse, privacy leakage, incorrect labels и contamination. Генератор не должен видеть правильные ответы защищённого holdout.

## 4. Distillation

Knowledge Distillation переносит поведение teacher model в student model, обычно меньшую и дешевле в serving.

Варианты:
- Logit distillation — student приближает распределение teacher.
- Response distillation — обучение на teacher-generated outputs.
- Feature distillation — передача промежуточных представлений.
- Task-specific distillation — перенос на ограниченный набор задач.

Мотивация: inference cost, latency, ограниченный hardware и специализированные задачи. Student не наследует все способности teacher; синтетические ответы могут переносить ошибки и bias. Нужны segment-level evals.

## 5. AI Gateway

AI Gateway — инфраструктурный слой между приложениями/агентами и model providers.

Возможные функции:
- единый API/provider abstraction;
- routing;
- authentication/key management;
- rate limits/quotas;
- retries/fallback;
- privacy-aware logging;
- caching;
- token/cost accounting;
- model allowlists;
- policy enforcement;
- observability.

Routing может направлять классификацию в дешёвую модель, сложное планирование — в сильную, чувствительные данные — в локальную модель, retrieval — в специализированный embedding provider.

Слишком агрессивная абстракция скрывает различия tool calling, context limits, structured output, safety behavior и error semantics. Нужны capability metadata и provider-specific escape hatches.

Gateway не обязан заменять Harness или бизнес-логику.

## 6. Cost Optimization

Полная стоимость включает:
- input/output tokens;
- embeddings/reranking;
- model hosting/GPU;
- vector DB/storage;
- orchestration/workers;
- external tools/APIs;
- observability/retention;
- retries/failed tasks;
- human review;
- ingestion/indexing.

Важная метрика:

**Cost per verified outcome = total system cost / number of verified successful outcomes.**

Дополнительные показатели: cost/request, cost/workflow, retry cost, human review cost, model/provider cost share.

Методы: сокращение нерелевантного контекста, retrieval вместо больших документов, caching, model routing, batching, smaller models для простых задач, bounded loops/tool calls, prompt compression, response length control, устранение бесполезных retries, fine-tuning/distillation при экономическом обосновании.

Нельзя оптимизировать только цену токена: дешёвая модель может чаще ошибаться и увеличивать retries и human review. Цель — минимальная стоимость достижения заданного качества и приемлемого риска.

## 7. Цикл оптимизации

~~~text
Define task and quality threshold
 -> build evaluation baseline
 -> measure latency and cost
 -> identify bottleneck
 -> choose intervention
 -> run controlled experiment
 -> compare quality / latency / cost / risk
 -> staged rollout
 -> monitor regression
~~~

## Вопросы для собеседования

1. Когда выбрать RAG, а когда fine-tuning?
2. LoRA vs full fine-tuning?
3. Как избежать data leakage?
4. Что оптимизирует DSPy и зачем нужна metric?
5. Distillation vs quantization?
6. Какие задачи решает AI Gateway?
7. Почему provider abstraction может скрывать различия?
8. Как посчитать стоимость успешной агентной задачи?
