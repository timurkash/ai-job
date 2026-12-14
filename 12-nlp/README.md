# Natural Language Processing (NLP)

- **Статус:** EXPLORING
- **Категория:** AI / Machine Learning / Language Technologies
- **Назначение:** систематизировать задачи, методы, модели и инженерные практики обработки естественного языка.
- **Область:** общий NLP, включая классические методы, нейросетевые подходы и современные Transformer/LLM-системы. Материал не привязан к конкретному продукту.

## 1. Что такое NLP

Natural Language Processing (обработка естественного языка, NLP) — область AI, объединяющая методы обработки, анализа, понимания и генерации человеческого языка.

NLP работает с текстом и речевыми представлениями, преобразуя неструктурированные языковые данные в:
- категории и оценки;
- структурированные сущности, отношения и события;
- поисковые индексы и ранжированные результаты;
- краткие представления и ответы;
- переводы и сгенерированный текст.

NLP пересекается с Machine Learning, Deep Learning, Computational Linguistics, Information Retrieval и Speech Technologies. Не каждая NLP-задача требует LLM: многие задачи решаются правилами, словарями, статистическими методами или небольшими специализированными моделями.

## 2. Уровни языкового анализа

| Уровень | Что изучает | Примеры |
|---|---|---|
| Orthography | Написание и графическая форма | Опечатки, нормализация |
| Morphology | Строение и формы слов | Лемма, часть речи, падеж |
| Lexical semantics | Значения слов | Полисемия, синонимия |
| Syntax | Структура предложения | Dependency parsing |
| Semantics | Значение выражений | Роли, отношения, смысл |
| Discourse | Связность текста | Связи между предложениями |
| Pragmatics | Смысл в контексте коммуникации | Намерение, имплицитный смысл |

Эти уровни не обязательно реализуются отдельными этапами pipeline. Современные нейросетевые модели часто изучают несколько уровней совместно.

## 3. Основные NLP-задачи

### 3.1. Text Classification

Присвоение тексту одной или нескольких категорий:
- sentiment analysis;
- topic classification;
- intent detection;
- spam detection;
- toxicity / abuse detection;
- language identification.

Постановки: binary, multiclass, multilabel, hierarchical classification.

### 3.2. Sequence Labeling и Token Classification

Назначение метки каждому токену или фрагменту последовательности:
- Part-of-Speech (POS) tagging;
- Named Entity Recognition (NER);
- chunking;
- slot filling;
- detection of sensitive spans.

Для NER часто используют BIO/BIOES-разметку: B — начало сущности, I — продолжение, O — вне сущности. Важно учитывать, что токены tokenizer не всегда совпадают со словами или символьными диапазонами исходного текста.

### 3.3. Information Extraction (IE)

Извлечение структурированной информации из текста:
- Entity Extraction;
- Relation Extraction;
- Event Extraction;
- Attribute Extraction;
- Temporal Expression Extraction;
- Open Information Extraction;
- Coreference Resolution.

Результатом может быть запись, граф, JSON-объект или набор троек. В production необходимы схемы, проверка типов, обработка неоднозначности и сохранение provenance — откуда именно извлечено утверждение.

### 3.4. Text Similarity и Semantic Search

- Exact / lexical matching.
- Fuzzy matching.
- Semantic similarity.
- Sentence/document embeddings.
- Semantic search.
- Duplicate и near-duplicate detection.
- Cross-encoder reranking.

Cosine similarity между embeddings — мера геометрической близости векторных представлений, но не универсальная вероятность смыслового совпадения.

### 3.5. Information Retrieval и Question Answering

- Search / retrieval.
- Query understanding и query expansion.
- Passage retrieval.
- Reranking.
- Extractive QA — ответ выбирается из исходного текста.
- Generative QA — ответ формируется моделью на основании контекста.
- Open-domain и closed-domain QA.

Retrieval отвечает за поиск подходящих источников; генерация ответа — отдельная задача. Качество итоговой системы зависит от обоих этапов.

### 3.6. Text Generation

- Language modeling.
- Conditional generation.
- Summarization.
- Paraphrasing.
- Data-to-text.
- Dialogue generation.
- Controlled generation.

Для генерации важны не только fluency, но и factuality, grounding, соблюдение формата, безопасность и соответствие инструкции.

### 3.7. Machine Translation

Автоматический перевод между языками:
- rule-based MT;
- Statistical MT;
- Neural MT;
- Transformer-based translation;
- terminology-constrained translation.

Метрики: BLEU, chrF, COMET; автоматические метрики следует дополнять человеческой оценкой, особенно для критичных текстов.

### 3.8. Дополнительные задачи

- Language Detection.
- Spelling Correction и Grammar Correction.
- Stemming и Lemmatization.
- Tokenization и Sentence Segmentation.
- Coreference Resolution.
- Natural Language Inference (NLI).
- Paraphrase Detection.
- Readability Assessment.
- Keyword / Keyphrase Extraction.
- Dialogue State Tracking.
- Text Alignment.
- Document Classification и Layout-aware NLP.

## 4. Подготовка и представление текста

### 4.1. Нормализация

- Unicode normalization.
- Приведение регистра, если задача допускает.
- Очистка или сохранение пунктуации в зависимости от задачи.
- Обработка HTML, разметки, специальных символов.
- Нормализация пробелов и переносов.
- Обработка URL, email, чисел и дат.
- Language detection при многоязычных данных.

Агрессивная очистка может уничтожить полезные сигналы: регистр, пунктуация, формат чисел и специальные символы иногда важны для смысла.

### 4.2. Sentence Segmentation и Tokenization

- Sentence segmentation: разделение текста на предложения.
- Word tokenization: разделение на слова.
- Subword tokenization: разбиение на подсловные единицы.
- Character tokenization: представление на уровне символов.

Основные subword-подходы:
- BPE (Byte Pair Encoding).
- WordPiece.
- Unigram Language Model.
- SentencePiece как toolkit, поддерживающий несколько алгоритмов.

Токен — единица конкретного tokenizer, а не обязательно слово. Разные модели могут по-разному токенизировать один и тот же текст.

### 4.3. Stemming и Lemmatization

- **Stemming:** эвристическое отсечение частей слова; результат не всегда является словарной формой.
- **Lemmatization:** приведение к лемме с учётом морфологии и иногда контекста.

Для языков с богатой морфологией выбор метода существенно влияет на качество.

### 4.4. Традиционные векторные представления

- Bag of Words.
- Count Vectorizer.
- TF-IDF.
- Character n-grams.
- Word n-grams.

Преимущества: простота, интерпретируемость и сильные baseline для многих классификационных задач. Ограничение: слабое моделирование контекста и семантики.

### 4.5. Embeddings

- Static word embeddings: Word2Vec, GloVe, FastText.
- Contextual embeddings: ELMo и Transformer hidden states.
- Sentence/document embeddings: векторы предложений и документов.
- Multilingual embeddings: совместное пространство для нескольких языков.

Embedding — числовое представление текста. Его качество зависит от модели, домена, языка, способа pooling и обучающей цели.

## 5. Классические NLP-методы

- Regular Expressions и rule-based extraction.
- Dictionaries и gazetteers.
- Finite-State Machines / Transducers.
- N-gram Language Models.
- Naive Bayes.
- Logistic Regression.
- Linear SVM.
- CRF (Conditional Random Fields).
- HMM (Hidden Markov Models).
- Topic Modeling: LDA, NMF.

Классические методы остаются полезны при малых данных, ограничениях latency, высокой объяснимости или стабильной структуре входа. Часто они подходят как baseline или как часть гибридной системы.

## 6. Neural NLP и Transformer

### 6.1. До Transformer

- RNN — обработка последовательности с рекуррентным состоянием.
- LSTM / GRU — варианты RNN, лучше сохраняющие долгосрочную информацию.
- CNN for text — локальные паттерны и n-gram-подобные признаки.
- Seq2Seq — encoder-decoder для преобразования последовательностей.
- Attention — механизм взвешенного доступа к элементам представления.

### 6.2. Transformer

Ключевые компоненты:
- Token embeddings и positional information.
- Self-Attention.
- Multi-Head Attention.
- Feed-Forward Network.
- Residual connections и Layer Normalization.
- Encoder, Decoder или Encoder-Decoder stack.

Типичные семейства:
- Encoder-only: BERT-подобные модели; часто используются для классификации, token classification и embeddings.
- Decoder-only: GPT-подобные модели; autoregressive generation.
- Encoder-Decoder: T5/BART-подобные модели; sequence-to-sequence задачи.

Подробная механика вынесена в отдельные материалы:
- [Transformer](../02-llm/transformer.md)
- [Attention](../02-llm/attention.md)
- [GPT](../02-llm/gpt.md)

## 7. NLP и LLM: границы понятий

NLP — широкая область обработки языка. LLM — один из классов моделей, способных решать множество языковых задач.

Различия:
- NLP включает правила, статистические модели, классический ML, Deep Learning и LLM.
- LLM может выполнять классификацию, извлечение, суммаризацию и генерацию через prompting или fine-tuning.
- Для узкой задачи небольшая специализированная модель может быть дешевле, быстрее и стабильнее LLM.
- LLM не гарантирует корректность извлечённых фактов и структурированных ответов.
- Retrieval, reranking, parsing, validation и бизнес-правила часто остаются отдельными компонентами системы.

## 8. Оценка качества NLP

Метрики выбираются под задачу; одна метрика редко описывает всё качество.

| Задача | Возможные метрики | Важные оговорки |
|---|---|---|
| Classification | Accuracy, Precision, Recall, F1, ROC-AUC, PR-AUC | Macro/micro/weighted averaging |
| NER / sequence labeling | Entity-level Precision, Recall, F1 | Строгость совпадения границ и типа сущности |
| Retrieval | Precision@k, Recall@k, MRR, MAP, NDCG | Отдельная оценка candidate retrieval и reranking |
| Similarity | Spearman/Pearson, ranking metrics | Нужны релевантные human judgments |
| Translation | BLEU, chrF, COMET | Не заменяют human evaluation |
| Summarization | ROUGE, BERTScore, factuality checks | Перефразирование затрудняет автоматическое сравнение |
| Generation | Task success, exact match, human eval | Проверять факты, формат, безопасность |
| Language Modeling | Perplexity | Низкая perplexity не гарантирует полезность ответа |

Для NER и IE нужно заранее определить, что считается правильным совпадением: exact span, overlap, правильный тип, нормализованная сущность или корректное отношение.

## 9. Многоязычность и особенности русского языка

Для multilingual NLP важны:
- качество tokenizer и покрытия языков;
- дисбаланс обучающих данных между языками;
- перенос между языками (cross-lingual transfer);
- смешение языков в одном тексте (code-switching);
- локальные варианты, транслитерация и орфографические варианты;
- качество разметки и тестовых наборов для каждого языка.

Для русского языка дополнительно важны:
- богатая флективная морфология;
- свободный порядок слов;
- омонимия и неоднозначность;
- падежные и числовые формы имён;
- склонение организаций и имён;
- кириллица, латиница и транслитерация;
- сложность точного сопоставления именных сущностей.

Нельзя автоматически переносить выводы, полученные на английском benchmark, на русскоязычную систему.

## 10. Production NLP pipeline

Пример общего pipeline:

```mermaid
flowchart TD
    A[Raw text] --> B[Ingestion and validation]
    B --> C[Language detection]
    C --> D[Normalization and segmentation]
    D --> E[Tokenization / representation]
    E --> F[Task model or NLP pipeline]
    F --> G[Post-processing and validation]
    G --> H[Structured output / search / user-facing result]
    H --> I[Evaluation and monitoring]
    I --> J[Dataset and model improvement]
```

В production нужно учитывать:
- версионирование tokenizer, модели, prompt и схемы вывода;
- offsets и связь результата с исходным текстом;
- confidence и abstention policy;
- неоднозначность, неполный текст и ошибки парсинга;
- latency, throughput и стоимость;
- privacy, PII и retention;
- prompt injection и недоверенное содержимое документов;
- multilingual regression tests;
- drift и изменение качества источников.

Для извлечения фактов полезно сохранять source span, document ID, модель/версию, метод извлечения, confidence и результат валидации. Структурированный JSON сам по себе не доказывает истинность извлечённой информации.

## 11. Типовые архитектурные решения

| Подход | Когда подходит | Ограничения |
|---|---|---|
| Rules / dictionaries | Узкая стабильная область, высокая точность правил | Сложно масштабировать на вариативный язык |
| TF-IDF + linear model | Быстрый baseline классификации/поиска | Ограниченная семантика |
| Specialized encoder | Повторяемая задача с размеченными данными | Нужны данные и обучение/адаптация |
| Embedding + vector search | Семантический retrieval | Требуются evaluation, фильтры и reranking |
| Cross-encoder reranker | Точная оценка пары query-document | Вычислительно дороже bi-encoder |
| LLM prompting | Быстрый прототип, гибкие инструкции | Стоимость, latency, вариативность, hallucinations |
| Fine-tuned LLM | Повторяемая задача и доступные данные | Обучение, обслуживание, риск регрессий |
| Hybrid pipeline | Комбинация правил, моделей и LLM | Сложнее orchestration и observability |

## 12. Практические задания

1. Построить baseline классификации текстов через TF-IDF + Logistic Regression.
2. Сравнить word n-grams и character n-grams на многоязычных или русскоязычных текстах.
3. Реализовать NER и оценить entity-level F1.
4. Сравнить stemming и lemmatization на наборе русских текстов.
5. Построить semantic search на sentence embeddings.
6. Сравнить bi-encoder retrieval и cross-encoder reranking.
7. Реализовать extractive и abstractive summarization и сравнить их ограничения.
8. Построить structured information extraction с проверкой JSON Schema и source spans.
9. Сравнить специализированную модель и LLM на одной фиксированной тестовой выборке.
10. Создать multilingual evaluation set и проверить качество отдельно по языкам.

Для каждого задания фиксировать dataset, split, baseline, метрики, ошибки, latency и стоимость.

## 13. Вопросы для самопроверки и собеседования

1. Чем NLP отличается от NLU и NLG?
2. Чем tokenization отличается от stemming и lemmatization?
3. Что такое Bag of Words и TF-IDF?
4. Чем static embeddings отличаются от contextual embeddings?
5. Как устроен Word2Vec на концептуальном уровне?
6. Чем BPE отличается от WordPiece?
7. Что такое POS tagging и NER?
8. Чем entity extraction отличается от entity resolution?
9. Как работает BIO-разметка?
10. Чем HMM отличается от CRF?
11. Как устроен encoder-only Transformer?
12. Чем bi-encoder отличается от cross-encoder?
13. Чем extractive summarization отличается от abstractive?
14. Почему cosine similarity не является вероятностью релевантности?
15. Как оценивать качество retrieval?
16. Почему BLEU не гарантирует качественный перевод?
17. Как измерять factuality сгенерированного summary?
18. Какие особенности русского языка усложняют NER?
19. Как сохранять provenance при извлечении структурированных фактов?
20. Когда специализированная NLP-модель предпочтительнее LLM?

## 14. Связанные материалы

- [Machine Learning](../01-fundamentals/machine-learning.md)
- [GPT](../02-llm/gpt.md)
- [Transformer](../02-llm/transformer.md)
- [Attention](../02-llm/attention.md)
- [RAG](../04-rag/)
- [AI Algorithm Map](../07-ai-architecture/ai-algorithm-map.md)

## 15. Источники для дальнейшего изучения

- [Stanford CS224N: Natural Language Processing with Deep Learning](https://web.stanford.edu/class/cs224n/)
- [Jurafsky & Martin — Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/)
- [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course/)
- [spaCy Course](https://course.spacy.io/)
- [NLTK Book](https://www.nltk.org/book/)
- [Stanza documentation](https://stanfordnlp.github.io/stanza/)
- [Universal Dependencies](https://universaldependencies.org/)

---

**Критерий освоения:** могу определить NLP-постановку, выбрать baseline и представление текста, сравнить rule-based, classical ML, neural и LLM-подходы, построить корректную оценку и объяснить production-ограничения.
