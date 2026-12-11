# 03. Данные, RAG и память агентных систем

- **Статус:** EXPLORING
- **Темы:** RAG 2.0, Vector DB, Memory Layers, Data Provenance, Synthetic Data

## 1. RAG и концепция RAG 2.0

Retrieval-Augmented Generation сочетает генерацию модели с поиском внешних данных. Модель получает релевантные источники, а не полагается только на параметры обучения.

**RAG 2.0 не является единым формальным стандартом.** Обычно термином обозначают более зрелую архитектуру, в которой ingestion, retrieval, filtering, reranking, grounding и evaluation проектируются как отдельные этапы.

### Ingestion pipeline

1. Collect — получить документы из разрешённых источников.
2. Parse — извлечь текст, таблицы и структуру.
3. Normalize — очистить и нормализовать.
4. Chunk — разбить на семантические фрагменты.
5. Enrich — добавить source ID, section, timestamps, access labels.
6. Embed — вычислить embeddings.
7. Index — сохранить в vector/hybrid index.
8. Validate — проверить полноту, дубликаты и качество.

### Query pipeline

~~~text
Question
 -> query understanding / rewrite
 -> authorization filters
 -> lexical retrieval (BM25)
 -> vector retrieval
 -> merge / deduplicate
 -> reranking
 -> context assembly
 -> grounded generation
 -> citation validation
~~~

Не каждый use case требует всех этапов. Сложность должна оправдываться измеримым улучшением.

### Методы retrieval

- Dense retrieval — семантическая близость embeddings.
- Sparse retrieval / BM25 — лексические совпадения и статистика терминов.
- Hybrid search — объединение lexical и semantic search.
- Reranking — повторное ранжирование top candidates более дорогой моделью.
- Metadata filtering — фильтр по tenant, source, time, type и permissions.
- Query rewrite/expansion — преобразование запроса для улучшения поиска.

Dense search может пропустить точные коды и идентификаторы; BM25 может не понять синонимы. Hybrid search может повысить recall, но требует настройки и evaluation.

### Grounding

Проверять:
- поддерживает ли source конкретное утверждение;
- корректна ли citation;
- не смешаны ли версии документов;
- имеет ли пользователь доступ к источнику;
- не выдаёт ли отсутствие retrieved evidence за доказательство отсутствия факта.

Citation не гарантирует корректность ответа.

## 2. Vector Database

Vector DB хранит embeddings и выполняет поиск по векторному сходству, часто вместе с metadata filtering.

Компоненты: vector, object ID, metadata, distance metric, index, namespace/collection, filtering, update/delete semantics.

Распространённые метрики: cosine similarity, dot product, Euclidean distance. Метрика должна соответствовать embedding model; embeddings разных моделей не следует считать взаимозаменяемыми.

ANN-подходы, например HNSW и IVF/PQ, обменивают recall на latency, память и стоимость. Оценивать нужно не только скорость query, но и end-to-end retrieval quality: Recall@k, MRR, nDCG, latency и answer quality.

Операционные вопросы: versioning embedding model, reindexing, schema evolution, tenant isolation, deletion propagation, backup/restore и index freshness.

## 3. Memory Layers

Память агента — управляемое хранение информации, полезной будущим задачам, а не просто весь transcript.

Концептуальные уровни:
- Working/context memory — текущий шаг.
- Short-term conversational memory — ограниченная история сессии.
- Episodic memory — события и прошлые задачи.
- Semantic memory — устойчивые факты и понятия.
- Procedural memory — проверенные процедуры, runbooks и skills.

Это концептуальная классификация, не обязательный набор отдельных БД.

### Lifecycle памяти

Candidate fact/event → classification → provenance/trust check → privacy/retention policy → deduplication → persistence with timestamp/source/confidence/scope → retrieval with freshness and permissions → correction or expiry.

### Memory poisoning

Недоверенный текст нельзя сохранять как долговременную инструкцию или подтверждённый факт. Память должна различать данные, наблюдения, выводы и инструкции, иметь provenance и механизм исправления.

## 4. Data Provenance

Data Provenance — прослеживаемость происхождения и преобразований данных.

Для важного факта фиксировать:
- исходную систему и документ;
- source ID и версию;
- timestamps;
- transformations;
- extraction model/process;
- confidence и validation status;
- access classification.

Provenance помогает расследовать неверный ответ, находить устаревшие данные, повторять pipeline, объяснять выводы и обеспечивать удаление из downstream indexes.

Для сложной системы полезен provenance graph: source document → parsed section → chunk → embedding → retrieval result → generated answer → decision.

## 5. Synthetic Data

Synthetic Data — искусственно сгенерированные данные для обучения, augmentation и тестирования.

Применения: редкие сценарии, edge cases, тестовые запросы, расширение небольшой выборки, adversarial examples.

Риски:
- генератор переносит собственные ошибки;
- distribution отличается от production;
- однообразие/mode collapse;
- privacy leakage;
- ошибочная разметка;
- train/test contamination.

Контроль: validity, diversity, coverage, label correctness, privacy, distribution similarity и downstream utility.

Синтетические данные не заменяют независимый real-world evaluation set. Holdout должен быть защищён от генератора и от оптимизации prompt под известные ответы.

## 6. Практика: RAG по инженерному репозиторию

Источники: README, ADR, OpenAPI, docs, issues, code comments, runbooks.

Индекс должен сохранять path, commit SHA, line ranges, permissions и версию документа; поддерживать hybrid search, reranking, citations и обновление при merge.

На вопрос «почему выбран PostgreSQL?» нужно извлечь ADR с обоснованием, а не случайное упоминание PostgreSQL в коде.

## Вопросы для собеседования

1. Почему vector search не равен качественному RAG?
2. Когда BM25 лучше dense retrieval?
3. Для чего нужен reranker?
4. Как версионировать embeddings?
5. Episodic vs semantic memory?
6. Как защищаться от memory poisoning?
7. Что даёт data provenance?
8. Почему synthetic test data не является независимым benchmark?
