# Карта алгоритмов и технологий AI Engineering

- **Статус:** EXPLORING
- **Категория:** AI Architecture / AI Engineering
- **Дата создания:** 2026-12-08
- **Назначение:** единая карта алгоритмов, моделей, методов и инженерных механизмов AI-систем
- **Связанные понятия:** ML, Deep Learning, LLM, Transformer, Embeddings, RAG, Agents, MLOps, LLMOps

> Это архитектурная карта предметной области, а не исчерпывающий каталог всех существующих алгоритмов. Она развивается по мере изучения. Названия технологий и примеры не означают, что все компоненты обязательны в каждой системе.

## 1. Зачем нужна эта карта

Современная AI-система не сводится к одной модели или одному алгоритму. Она собирается из компонентов, каждый из которых решает отдельную задачу: обработка данных, обучение, представление информации, поиск, генерация, оркестрация, оценка качества и эксплуатация.

Компоненты могут разрабатываться независимо, заменяться альтернативами и комбинироваться. Однако они не полностью независимы: между ними существуют контракты, зависимости, ограничения совместимости и компромиссы.

**Цель карты — понимать пространство инженерных решений:** какие задачи существуют, какими методами они решаются, какие компоненты взаимодействуют и что можно заменить без перестройки всей системы.

## 2. Как читать карту: пять разных сущностей

| Категория | Что означает | Примеры |
|---|---|---|
| **Algorithm** | Формальный вычислительный метод решения задачи | Attention, AdamW, BM25, HNSW, Beam Search |
| **Model / Model architecture** | Архитектура или обученная параметризованная функция | Transformer, BERT, GPT, E5, BGE |
| **Training method** | Метод получения или адаптации параметров модели | Pretraining, SFT, LoRA, DPO |
| **Engineering mechanism** | Способ организации, ускорения или распределения вычислений | KV Cache, batching, quantization, tensor parallelism |
| **Tool / Framework / Platform** | Программный инструмент или платформа, реализующая часть системы | PyTorch, vLLM, Ollama, FAISS, LangGraph |

Это практическое разделение, а не строгая онтология. Например, Transformer — семейство архитектур, а конкретная GPT-модель — обученная модель, построенная на decoder-only Transformer.

## 3. Карта жизненного цикла AI-системы

~~~mermaid
flowchart TD
    A["Данные и источники"] --> B["Data Processing"]
    B --> C["Representation: Tokenization / Features / Embeddings"]
    C --> D["Model Architecture"]
    D --> E["Training / Fine-tuning"]
    E --> F["Evaluation & Alignment"]
    F --> G["Model Artifact"]
    G --> H["Inference / Serving"]
    H --> I["Application: RAG / Agents / API"]
    I --> J["Production Monitoring"]
    J --> K["Feedback / New Data"]
    K --> B
    J --> L["Evaluation & Improvement"]
    L --> E
~~~

Схема показывает типичный цикл, но не универсальный конвейер. Например, RAG-приложение может использовать готовую embedding-модель и готовую LLM без собственного обучения.

## 4. Уровень A. Математические и алгоритмические основы

| Область | Методы / алгоритмы | Назначение |
|---|---|---|
| Линейная алгебра | Matrix multiplication, dot product, norms, SVD | Операции над векторами и матрицами |
| Вероятность | Bayes' theorem, distributions, conditional probability | Моделирование неопределённости |
| Статистика | Estimation, hypothesis testing, confidence intervals | Выводы по данным |
| Оптимизация | Gradient Descent, SGD, Adam, AdamW | Поиск параметров, минимизирующих функцию потерь |
| Численные методы | Numerical stability, mixed precision | Устойчивость и эффективность вычислений |
| Информация | Entropy, cross-entropy, KL divergence | Измерение неопределённости и различия распределений |

**Связи:** линейная алгебра используется в embeddings и нейросетях; вероятность — в ML и генерации; оптимизация — в обучении; информационные меры — в loss functions и alignment.

## 5. Уровень B. Данные и представление информации

### 5.1. Подготовка данных

| Задача | Методы | Результат |
|---|---|---|
| Очистка | Deduplication, normalization, filtering | Более качественный набор данных |
| Разметка | Manual labeling, weak supervision, synthetic labeling | Примеры с целевыми метками |
| Разделение | Train / validation / test split | Наборы для обучения и оценки |
| Аугментация | Data augmentation, back-translation, perturbation | Дополнительные варианты данных |
| Обработка последовательностей | Padding, truncation, packing | Батчи совместимого формата |

### 5.2. Tokenization

| Метод | Основная идея |
|---|---|
| BPE | Постепенное объединение частых пар символов/токенов |
| WordPiece | Построение подсловного словаря с критерием вероятности |
| Unigram Language Model | Выбор токенизации из вероятностной модели сегментаций |
| Character / Byte-level | Представление на уровне символов или байтов |

**Вход:** текст или последовательность байтов. **Выход:** последовательность token IDs.

Tokenizer — отдельный компонент относительно нейросетевой архитектуры, но его словарь и правила должны соответствовать модели, для которой он обучен или выбран.

### 5.3. Представления (Representations)

| Подход | Примеры | Назначение |
|---|---|---|
| Sparse representations | Bag of Words, TF-IDF | Разреженные признаки |
| Static word embeddings | Word2Vec, GloVe, FastText | Векторные представления слов |
| Contextual embeddings | BERT hidden states, Transformer representations | Представления, зависящие от контекста |
| Sentence / Text embeddings | Sentence-BERT, E5, BGE | Векторы предложений, запросов и документов |
| Multimodal embeddings | CLIP-like joint embeddings | Общие пространства представления разных модальностей |

Необходимо различать **внутренние hidden states языковой модели** и **специализированные embeddings для семантического поиска**. Они могут иметь одинаковую форму — вектор фиксированной размерности, — но обучаться для разных целей и не быть взаимозаменяемыми.

### 5.4. Обучение embedding-моделей

| Метод | Назначение |
|---|---|
| Contrastive Learning | Сближение положительных пар и разделение отрицательных |
| Triplet Loss | Обучение на anchor / positive / negative |
| Multiple Negatives Ranking Loss | Использование других примеров батча как отрицательных |
| Knowledge Distillation | Перенос поведения более крупной модели в компактную |
| Matryoshka Representation Learning | Обучение представлений, полезных при разных размерностях вектора |

**Контракт:** embedding-модель принимает текст или мультимодальный объект и возвращает вектор или набор векторов. Важны размерность, нормализация, pooling, tokenizer, версия модели и смысл embedding space.

## 6. Уровень C. Архитектуры моделей

| Семейство | Примеры | Типичные задачи |
|---|---|---|
| Feedforward / MLP | Perceptron, MLP, Feed-Forward Network | Базовые нелинейные преобразования, классификация и регрессия |
| Linear / Logistic Models | Linear Regression, Logistic Regression | Регрессия и классификация |
| Tree-based Models | Decision Tree, Random Forest, XGBoost, LightGBM | Табличные данные |
| CNN | LeNet, ResNet, EfficientNet, U-Net | Изображения, локальные и пространственные признаки |
| RNN family | RNN, LSTM, GRU | Последовательности и временные зависимости |
| Transformer Encoder | BERT, RoBERTa | Контекстное представление, классификация |
| Transformer Decoder | GPT-подобные модели | Авторегрессионная генерация |
| Encoder–Decoder Transformer | T5, оригинальный Transformer | Преобразование одной последовательности в другую |
| Graph Neural Networks (GNN) | GCN, GraphSAGE, GAT | Данные, представленные графами: узлы и связи |
| State Space Models (SSM) | S4, Mamba | Последовательности и эффективная обработка контекста |
| Multimodal Architectures | CLIP, vision-language models | Совместная обработка нескольких модальностей |

Архитектура определяет вычислительную структуру модели, но сама по себе не задаёт все детали обучения, inference и эксплуатации.

### 6.1. Основные компоненты Transformer

- Token embeddings и positional information.
- Self-Attention / Cross-Attention.
- Multi-Head Attention.
- Feed-Forward Network (FFN / MLP).
- Residual connections.
- Layer Normalization или RMSNorm.
- Маски и правила доступности позиций.

Подробнее: [Transformer](../02-llm/transformer.md), [Attention](../02-llm/attention.md).

### 6.2. Классификация Attention по независимым осям

| Ось | Варианты | Критерий |
|---|---|---|
| Источник Q и K/V | Self / Cross | Одна или разные последовательности |
| Доступность позиций | Bidirectional / Causal | Какие позиции разрешено учитывать |
| Организация вычисления | Single-Head / Multi-Head | Одна или несколько attention heads |

Эти оси не следует смешивать: Multi-Head — способ организации вычисления, а Self/Cross и Bidirectional/Causal описывают другие свойства.

### 6.3. Другие семейства нейросетевых архитектур

Помимо CNN, RNN и Transformer существуют другие важные семейства. Их полезно рассматривать не как конкурирующий закрытый список, а как разные способы организации вычислений и представления данных.

#### MLP (Multi-Layer Perceptron)

MLP — сеть прямого распространения (feedforward), состоящая из последовательности полносвязных слоёв. Каждый нейрон слоя получает значения от всех нейронов предыдущего слоя.

Упрощённо один слой вычисляет:

$
h = \sigma(Wx + b)
$

где $x$ — входной вектор, $W$ — матрица весов, $b$ — смещение, а $\sigma$ — функция активации.

MLP применяется для классификации и регрессии, обработки табличных признаков и как компонент более сложных архитектур. Например, FFN/MLP-блок входит в каждый стандартный блок Transformer. Поэтому MLP не является альтернативой Transformer во всех случаях: он может быть его составной частью.

#### GNN (Graph Neural Networks)

GNN предназначены для данных, естественно представимых графом: узлы связаны рёбрами. Узлом может быть человек, компания, документ или событие; ребро описывает отношение между ними.

Типовой механизм — message passing: узел агрегирует информацию от соседей и обновляет своё представление.

$
h_v^{(k+1)} = UPDATE\left(h_v^{(k)}, AGGREGATE\left(\{h_u^{(k)}: u \in N(v)\}\right)\right)
$

Здесь $N(v)$ — соседи узла $v$, а $k$ — номер слоя/итерации распространения сообщений.

Примеры семейств:
- **GCN** — Graph Convolutional Network;
- **GraphSAGE** — агрегирование признаков соседей с возможностью обобщения на новые узлы;
- **GAT** — Graph Attention Network, использующая attention для взвешивания соседей.

GNN полезны для рекомендаций, анализа социальных и биологических сетей, fraud detection и задач на графах знаний. Для графа сущностей и событий они могут быть одним из вариантов моделирования связей, но наличие графа само по себе ещё не означает, что нужна GNN: иногда достаточно SQL, graph database, правил или обычной ML-модели.

#### SSM (State Space Models) и Mamba

State Space Models описывают изменение скрытого состояния системы под воздействием входной последовательности. В дискретной форме:

$
h_t = Ah_{t-1} + Bx_t
$

$
y_t = Ch_t + Dx_t
$

где $x_t$ — вход, $h_t$ — внутреннее состояние, $y_t$ — выход, а $A,B,C,D$ — параметры модели.

SSM имеют математические связи с динамическими системами и рекуррентной обработкой последовательностей. Современные нейросетевые SSM-подходы, например S4 и Mamba, используют специальные вычислительные схемы для эффективной работы с длинными последовательностями. Mamba добавляет селективный механизм, позволяющий динамически учитывать содержимое входа.

Не следует считать SSM просто новым названием RNN: математическая идея состояния родственна рекуррентным моделям, но конкретные параметризации и способы вычисления могут существенно отличаться.

### 6.4. Генеративные архитектуры и парадигмы

Следующие подходы важны для генеративного AI, но находятся не совсем на той же классификационной оси, что CNN, RNN или Transformer. Они описывают способ построения и обучения генеративной модели; внутри них могут использоваться разные нейросетевые архитектуры.

| Подход | Основная идея | Типичные варианты / компоненты | Применение |
|---|---|---|---|
| Autoencoder (AE) | Encoder сжимает вход в latent representation, decoder восстанавливает его | Convolutional AE, Denoising AE | Сжатие, реконструкция, извлечение признаков |
| Variational Autoencoder (VAE) | Обучает вероятностное латентное представление и генерирует объекты из него | Encoder + probabilistic latent space + decoder | Генерация, latent representations |
| GAN | Generator создаёт образцы, Discriminator учится отличать их от реальных | DCGAN, StyleGAN, CycleGAN | Генерация изображений и других данных |
| Diffusion | Модель учится обращать процесс постепенного добавления шума | DDPM; U-Net или Transformer как backbone | Генерация изображений, аудио и других данных |

**Autoencoder** обучается восстанавливать вход через сжатое представление. В классическом AE encoder отображает $x$ в latent vector $z$, а decoder восстанавливает $\hat{x}$. VAE отличается тем, что задаёт распределение в латентном пространстве и использует вероятностное обучение.

**GAN (Generative Adversarial Network)** состоит из двух моделей:
- Generator создаёт синтетические примеры;
- Discriminator оценивает, похожи ли примеры на реальные.

Они обучаются в состязательной схеме. GAN — генеративная парадигма, а Generator и Discriminator могут быть построены на CNN, MLP и других блоках.

**Diffusion models** обучаются восстанавливать данные из зашумлённых состояний. В прямом процессе к данным постепенно добавляется шум, а обученная модель предсказывает, как его удалить. Diffusion — не одна фиксированная архитектура: в качестве backbone могут использоваться U-Net или Transformer.

### 6.5. Специализированные и перспективные архитектуры

| Семейство | Основная идея | Где встречается |
|---|---|---|
| Siamese Networks | Две ветви с общими весами кодируют объекты для сравнения их представлений | Similarity search, verification, metric learning |
| Neural ODE | Изменение скрытого состояния описывается непрерывным дифференциальным уравнением | Научное моделирование, непрерывные динамические процессы |
| Spiking Neural Networks (SNN) | Информация передаётся дискретными импульсами (spikes) | Нейроморфные вычисления, исследования энергоэффективности |

### 6.6. Почему эти семейства не образуют один взаимоисключающий список

Классификация нейросетей многомерна. Одно и то же решение можно описать сразу по нескольким осям:

- **Способ организации вычислений:** MLP, CNN, RNN, Transformer, GNN, SSM.
- **Роль в модели:** encoder, decoder, backbone, prediction head.
- **Генеративная парадигма:** autoregressive generation, VAE, GAN, diffusion.
- **Способ обучения:** supervised learning, self-supervised learning, contrastive learning, reinforcement learning.
- **Модификация архитектуры:** residual connections, attention, mixture of experts.

Примеры комбинаций:
- GPT — decoder-only Transformer с autoregressive training objective.
- BERT — Transformer Encoder, обучавшийся с masked language modeling.
- ResNet — CNN с residual connections.
- Vision Transformer — Transformer, применённый к представлению изображения в виде последовательности патчей.
- GAT — GNN, использующая attention при агрегации соседей.
- Stable Diffusion — diffusion-подход с latent space и U-Net в классической версии.
- Transformer FFN — MLP-блок внутри Transformer.

**Практический вывод:** при обсуждении модели нужно уточнять, о какой оси идёт речь. «Transformer или diffusion?» — не всегда корректное противопоставление: diffusion-модель может использовать Transformer как backbone. Аналогично GAN — не один конкретный тип слоёв, а состязательная схема обучения генеративной системы.

### 6.7. Приоритет изучения для AI Engineer

Для понимания современных AI/LLM-систем разумно двигаться поэтапно:

1. **MLP и базовые feedforward-сети** — фундамент полносвязных нейросетевых блоков.
2. **CNN** — свёртки, локальные признаки, residual connections.
3. **RNN, LSTM, GRU** — рекуррентное состояние и обработка последовательностей.
4. **Transformer** — attention, encoder/decoder, causal generation.
5. **GNN** — полезны при работе с графовыми данными и отношениями.
6. **SSM / Mamba** — альтернативные механизмы обработки длинных последовательностей.
7. **AE / VAE / GAN / Diffusion** — отдельный блок для понимания генеративных подходов.

Это не рейтинг важности для всех вакансий. Приоритет зависит от предметной области и задач конкретной системы. Для LLM Engineer Transformer, inference и retrieval обычно важнее глубокого изучения GAN; для Computer Vision или генерации изображений набор приоритетов будет другим.

## 7. Уровень D. Обучение и адаптация моделей

### 7.1. Training pipeline

| Этап / метод | Назначение |
|---|---|
| Pretraining | Обучение общих закономерностей на большом корпусе |
| Continued Pretraining | Дополнительное предобучение на специализированных данных |
| Supervised Fine-Tuning (SFT) | Обучение на размеченных примерах целевого поведения |
| Instruction Tuning | Обучение следованию инструкциям |
| Domain Adaptation | Адаптация к предметной области |
| Preference Optimization | Оптимизация поведения по предпочтениям |

### 7.2. Loss functions

| Loss | Типичное применение |
|---|---|
| Cross-Entropy | Классификация и next-token prediction |
| Mean Squared Error (MSE) | Регрессия |
| Binary Cross-Entropy | Бинарная классификация |
| Contrastive Loss | Обучение представлений |
| Triplet Loss | Metric learning |
| KL Divergence | Сопоставление распределений, distillation и regularization |

Выбор loss зависит от постановки задачи и формата целевых данных.

### 7.3. Optimizers

- SGD и Momentum.
- Adam.
- AdamW.
- Adafactor.
- Другие специализированные оптимизаторы.

Optimizer обновляет параметры на основании градиентов и выбранной схемы оптимизации. Он не определяет архитектуру модели.

### 7.4. Parameter-efficient fine-tuning

| Метод | Идея |
|---|---|
| LoRA | Обучение низкоранговых адаптеров к весам |
| QLoRA | LoRA при использовании квантованной базовой модели |
| Adapters | Добавление небольших обучаемых модулей |
| Prefix Tuning | Обучаемые префиксные представления |
| Prompt Tuning | Обучаемые soft prompts |

PEFT позволяет адаптировать крупные модели с меньшим количеством обучаемых параметров, но не устраняет необходимость в корректных данных и оценке результата.

### 7.5. Alignment и preference optimization

- RLHF — обучение с использованием человеческих предпочтений и reward model.
- PPO — один из алгоритмов policy optimization, применявшийся в RLHF.
- DPO — оптимизация политики непосредственно на предпочтительных и непредпочтительных примерах.
- RLAIF — использование AI-generated feedback в процессе alignment.

Эти методы не являются синонимами. Они различаются целями, данными, вычислительной схемой и требованиями к инфраструктуре.

## 8. Уровень E. Inference и генерация

### 8.1. Decoding

| Метод / параметр | Назначение |
|---|---|
| Greedy Decoding | Выбор токена с максимальной вероятностью |
| Beam Search | Поиск нескольких перспективных последовательностей |
| Temperature | Изменение остроты распределения вероятностей |
| Top-K Sampling | Выбор из K наиболее вероятных токенов |
| Top-P / Nucleus Sampling | Выбор минимального набора токенов с суммарной вероятностью не ниже P |
| Repetition Penalty | Снижение склонности к повторениям |

Decoding — стратегия получения последовательности из распределений, которые выдаёт модель. Он не меняет веса модели.

### 8.2. Этапы inference

- **Prefill:** обработка входного контекста и вычисление представлений/состояния для начала генерации.
- **Decode:** последовательная генерация новых токенов.
- **KV Cache:** сохранение ранее вычисленных Key/Value для повторного использования.
- **Batching:** совместная обработка нескольких запросов.
- **Streaming:** передача результата по мере генерации.

### 8.3. Оптимизация inference

| Метод | Что оптимизирует |
|---|---|
| Quantization | Размер весов и/или вычислительную стоимость |
| Pruning | Удаление части параметров или структур |
| Distillation | Перенос поведения в меньшую модель |
| FlashAttention | Эффективность вычисления Attention и доступ к памяти |
| Paged Attention | Управление KV Cache блоками памяти |
| Continuous Batching | Динамическое формирование батчей запросов |
| Speculative Decoding | Ускорение генерации с помощью draft-модели |
| Tensor Parallelism | Разделение вычислений/весов по устройствам |
| Pipeline Parallelism | Разделение слоёв между устройствами |
| Data Parallelism | Параллельная обработка разных данных/батчей |

**Важно:** quantization, FlashAttention и batching решают разные проблемы и могут применяться совместно. Не каждый метод ускоряет каждую модель или аппаратную конфигурацию.

## 9. Уровень F. Search, Retrieval и RAG

RAG — архитектурный подход, который соединяет поиск внешней информации с генерацией. Он использует несколько самостоятельных алгоритмов.

### 9.1. Индексация и поиск

| Задача | Методы |
|---|---|
| Lexical search | Inverted Index, TF-IDF, BM25 |
| Dense retrieval | Embedding similarity, Dot Product, Cosine Similarity |
| Approximate Nearest Neighbors | HNSW, IVF, Product Quantization |
| Hybrid retrieval | Комбинация lexical и dense search |
| Filtering | Metadata filtering, access-control filtering |

### 9.2. Ranking и обработка запроса

| Задача | Методы |
|---|---|
| Result fusion | Reciprocal Rank Fusion (RRF), weighted fusion |
| Reranking | Cross-Encoder, BGE Reranker |
| Query rewriting | Переформулирование запроса |
| Query expansion | Добавление терминов и альтернатив |
| Multi-query retrieval | Поиск по нескольким вариантам запроса |
| Context compression | Сжатие и отбор найденного контекста |

### 9.3. Подготовка документов

- Fixed-size chunking.
- Recursive chunking.
- Semantic chunking.
- Structure-aware chunking.
- Overlap.
- Parent-child retrieval.

### 9.4. Типовой RAG pipeline

~~~mermaid
flowchart TD
    A["Documents"] --> B["Parsing / Cleaning"]
    B --> C["Chunking"]
    C --> D["Embedding Model"]
    D --> E["Vector Index"]
    A --> F["Metadata / Lexical Index"]
    F --> G["BM25"]
    Q["User Query"] --> H["Query Processing"]
    H --> I["Dense Retrieval"]
    H --> G
    E --> I
    I --> J["Fusion"]
    G --> J
    J --> K["Reranking"]
    K --> L["Context Construction"]
    L --> M["LLM"]
    M --> N["Answer + References"]
~~~

RAG не является одним алгоритмом. Это композиция индексации, retrieval, ranking, подготовки контекста и генерации.

## 10. Уровень G. Agents и orchestration

| Компонент / подход | Назначение |
|---|---|
| Prompt / Instruction | Задание поведения и ограничений |
| Tool Calling | Передача управления внешним инструментам |
| Planning | Декомпозиция цели на шаги |
| State Management | Хранение текущего состояния выполнения |
| Memory | Использование информации между шагами/сессиями |
| Workflow Orchestration | Управление последовательностью задач |
| Human-in-the-loop | Контроль и подтверждение человеком |
| Multi-Agent Coordination | Координация нескольких специализированных агентов |

### 10.1. Подходы к orchestration

- Sequential workflows.
- Routing.
- Parallel execution.
- Supervisor / worker.
- Planner / executor.
- Graph-based workflows.
- Event-driven workflows.

### 10.2. Протоколы и контракты взаимодействия

| Технология / стандарт | Что описывает |
|---|---|
| REST / HTTP | Взаимодействие через HTTP API |
| gRPC | RPC-взаимодействие и контракт сервисов |
| WebSocket | Двусторонний канал связи |
| MCP | Стандартизованное взаимодействие AI-приложений с tools и context |
| A2A | Взаимодействие между агентами |
| OpenAPI | Описание HTTP API-контрактов; это не транспортный протокол |
| JSON Schema | Структурные ограничения формата данных; это не сетевой протокол |

Не смешивать протокол, формат данных, API-контракт, framework и платформу.

## 11. Уровень H. Evaluation и качество

### 11.1. Оценка моделей

| Область | Метрики / методы |
|---|---|
| Classification | Accuracy, Precision, Recall, F1, ROC-AUC |
| Regression | MAE, MSE, RMSE, R² |
| Retrieval | Recall@K, Precision@K, MRR, NDCG |
| Generation | Exact Match, task-specific metrics, human evaluation |
| Language modeling | Perplexity |
| Calibration | Calibration Error, reliability diagrams |
| Preference | Pairwise preference, win rate |

### 11.2. Оценка RAG

- Context Precision.
- Context Recall.
- Faithfulness / Groundedness.
- Answer Relevance.
- Retrieval Recall@K.
- Citation correctness.

Метрики и определения могут отличаться между evaluation frameworks. Нужно фиксировать точную методику и набор данных.

### 11.3. Оценка агентов

- Task success rate.
- Tool selection accuracy.
- Tool execution success.
- Number of steps / tool calls.
- Latency.
- Cost per task.
- Recovery rate after errors.
- Policy / safety violations.

### 11.4. Методы тестирования

- Golden datasets.
- Regression tests.
- LLM-as-a-Judge.
- Human evaluation.
- A/B testing.
- Stress / load testing.
- Adversarial testing.
- Online monitoring.

LLM-as-a-Judge — способ оценки, а не гарантия объективности. Нужны калибровка, контроль смещений и выборочная проверка человеком.

## 12. Уровень I. MLOps, LLMOps и production infrastructure

| Область | Механизмы / инструменты | Назначение |
|---|---|---|
| Experiment Tracking | MLflow и аналоги | Учёт экспериментов |
| Model Registry | Model registry | Версионирование и продвижение моделей |
| Data / Model Versioning | DVC и аналоги | Воспроизводимость |
| Pipeline Orchestration | Airflow, Kubeflow и аналоги | Запуск ML-процессов |
| Serving | vLLM, Triton, Ollama и другие | Развёртывание моделей |
| Observability | Logs, metrics, traces | Диагностика работы |
| LLM Observability | Langfuse и аналоги | Трассировка LLM-вызовов, промптов и оценок |
| CI/CD | Build, test, deploy pipelines | Надёжная доставка изменений |
| Infrastructure | Docker, Kubernetes, GPU scheduling | Развёртывание и масштабирование |
| Secrets / Security | Secret management, IAM, network policies | Защита доступа и данных |
| Cost Management | Token accounting, GPU utilization, FinOps | Контроль стоимости |

MLOps и LLMOps пересекаются. LLMOps добавляет специфические аспекты: prompt/version management, токены, model routing, tracing цепочек, оценку генерации и агентных траекторий.

## 13. Сводная карта: задача → варианты решений

| Задача | Возможные варианты |
|---|---|
| Преобразовать текст в токены | BPE, WordPiece, Unigram |
| Получить вектор текста | E5, BGE, Sentence-BERT |
| Обучить модель | Pretraining, SFT, continued pretraining |
| Адаптировать большую модель | LoRA, QLoRA, Adapters, DPO |
| Обработать контекст | Self-Attention, Cross-Attention |
| Сгенерировать токены | Greedy, Beam Search, Top-K, Top-P |
| Ускорить inference | KV Cache, FlashAttention, batching, speculative decoding |
| Уменьшить память модели | Quantization, pruning, distillation |
| Найти документы | BM25, dense retrieval, HNSW, IVF |
| Объединить результаты поиска | Hybrid Search, RRF |
| Улучшить порядок результатов | Cross-Encoder reranking |
| Управлять действиями AI | Tool Calling, Planning, Workflow Orchestration |
| Оценить качество | Metrics, Golden Dataset, LLM-as-a-Judge, Human Evaluation |
| Эксплуатировать модель | Serving, monitoring, tracing, CI/CD |

## 14. Зависимости и взаимозаменяемость компонентов

Главная архитектурная идея: **компоненты могут быть заменяемыми, если сохраняются их контракты и совместимость**.

| Компонент | Возможная замена | Что нужно проверить |
|---|---|---|
| Embedding model | E5 ↔ BGE | Размерность, метрика, качество, версия embedding space |
| Vector index | HNSW ↔ IVF | Recall/latency, параметры индекса, масштаб |
| Lexical search | BM25 ↔ другой lexical ranker | Анализатор, токенизация, ranking behavior |
| Reranker | Один Cross-Encoder ↔ другой | Входной формат, max sequence length, latency |
| LLM | Одна совместимая модель ↔ другая | API, tokenizer, контекст, качество, лицензия |
| Inference engine | vLLM ↔ другой serving runtime | Поддержка модели, API, batching, quantization |
| Agent orchestrator | LangGraph ↔ другой workflow engine | State model, persistence, retries, human approval |

Замена не всегда локальна:

- Замена embedding-модели обычно требует переиндексации документов и запросов в одном новом embedding space.
- Изменение tokenizer может повлиять на длину последовательностей и совместимость с весами модели.
- Замена LLM может потребовать пересмотра prompt templates, structured output, tool calling и evals.
- Замена vector index обычно не требует изменения embedding space, но меняет параметры качества/скорости поиска.
- Замена inference engine может затронуть batching, streaming, observability и эксплуатационные настройки.

### 14.1. Контракт компонента

Для каждого компонента полезно фиксировать:

1. **Purpose:** какую задачу решает.
2. **Input:** формат, тип, размерность и ограничения входа.
3. **Output:** формат и семантика результата.
4. **Dependencies:** от каких компонентов зависит.
5. **Alternatives:** какие есть альтернативы.
6. **Quality:** как измеряется качество.
7. **Performance:** latency, throughput, memory, resource usage.
8. **Failure modes:** типичные ошибки и деградации.
9. **Compatibility:** что должно совпадать для замены.
10. **Cost:** стоимость вычислений и эксплуатации.

## 15. Как выбирать алгоритм или технологию

1. Сформулировать задачу и требования.
2. Определить метрики успеха.
3. Установить ограничения по данным, latency, throughput, памяти и бюджету.
4. Выбрать несколько подходящих методов.
5. Сравнить на репрезентативном наборе данных.
6. Оценить качество, стоимость и сложность эксплуатации.
7. Проверить поведение при ошибках и деградации.
8. Зафиксировать решение и причины выбора.

Архитектурный trade-off обычно существует между качеством, стоимостью, скоростью, сложностью, надёжностью и контролируемостью.

## 16. Что важно не путать

- Алгоритм не равен модели.
- Архитектура модели не равна обученным весам.
- Embedding не равен токенизации.
- Hidden state не обязательно является хорошим retrieval embedding.
- Attention не равен всему Transformer.
- Decoding не является обучением модели.
- Quantization не равна pruning.
- RAG не является моделью и не является одним алгоритмом.
- Vector database не создаёт embeddings сама по себе (если только в ней отдельно не встроен соответствующий inference-компонент).
- Agent не равен LLM: агентная система включает модель, состояние, инструменты и управляющую логику.
- OpenAPI — описание API, JSON — формат данных, HTTP — протокол прикладного уровня.
- Framework не равен алгоритму, а библиотека не равна архитектуре.

## 17. Как изучать карту

Не нужно пытаться выучить всё сразу. Для каждой области:

1. Понять задачу, которую решает компонент.
2. Разобрать базовый алгоритм.
3. Изучить 2–3 альтернативы.
4. Понять входы, выходы и зависимости.
5. Сравнить качество, latency, стоимость и ограничения.
6. Реализовать небольшой эксперимент.
7. Зафиксировать выводы и вопросы для собеседования.

Рекомендуемая последовательность:

1. Математические основы и базовый ML.
2. Tokenization, embeddings и Transformer.
3. Attention, обучение и fine-tuning.
4. Inference, decoding и оптимизация.
5. Retrieval и RAG.
6. Agents и orchestration.
7. Evaluation.
8. MLOps / LLMOps и production architecture.

## 18. Вопросы для самопроверки и собеседования

1. Чем алгоритм отличается от модели и архитектуры модели?
2. Почему embedding-модель и LLM могут использовать Transformer, но решать разные задачи?
3. Почему замена embedding-модели обычно требует переиндексации?
4. Чем optimizer отличается от loss function?
5. Чем SFT отличается от LoRA?
6. Чем quantization отличается от distillation и pruning?
7. Почему KV Cache ускоряет autoregressive inference?
8. Чем BM25 отличается от dense retrieval?
9. Почему hybrid search может быть лучше только vector search?
10. Для чего нужен reranker?
11. Почему RAG — это архитектурный pipeline, а не один алгоритм?
12. Какие компоненты агентной системы можно заменить независимо?
13. Как проверить, что замена модели не ухудшила качество продукта?
14. Какие метрики важны для inference serving?
15. Как выбирать между качеством, latency и стоимостью?

## 19. Источники и дальнейшее расширение

При детализации отдельных разделов следует отдавать предпочтение первоисточникам:

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [BERT: Pre-training of Deep Bidirectional Transformers](https://arxiv.org/abs/1810.04805)
- [Sentence-BERT](https://arxiv.org/abs/1908.10084)
- [LoRA](https://arxiv.org/abs/2106.09685)
- [QLoRA](https://arxiv.org/abs/2305.14314)
- [Direct Preference Optimization](https://arxiv.org/abs/2305.18290)
- [FlashAttention](https://arxiv.org/abs/2205.14135)
- [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401)
- [Sentence Transformers documentation](https://www.sbert.net/)
- [Hugging Face documentation](https://huggingface.co/docs)
- [vLLM documentation](https://docs.vllm.ai/)
- [MLflow documentation](https://mlflow.org/docs/latest/index.html)
- [LangGraph documentation](https://docs.langchain.com/oss/python/langgraph/overview)

---

*Карта является живым документом. Новые алгоритмы и технологии следует добавлять в соответствующий функциональный слой, указывая задачу, входы, выходы, зависимости, альтернативы и способы оценки. Не превращать карту в перечень брендов и библиотек.*
