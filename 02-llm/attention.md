# Attention: Bidirectional, Causal и Cross-Attention

**Статус:** EXPLORING  
**Категория:** LLM fundamentals / Transformer / Attention  
**Дата:** 2026-12-08  
**Связанные понятия:** Transformer, Encoder, Decoder, Self-Attention, GPT, BERT, T5, Query, Key, Value, Causal Mask, Multi-Head Attention

## 1. Два независимых вопроса об Attention

Attention позволяет модели определять, на какие элементы последовательности нужно обратить внимание при формировании представления текущего элемента.

Различаем два аспекта:

1. **Источник информации:** одна и та же последовательность (Self-Attention) или другая последовательность (Cross-Attention).
2. **Доступные позиции внутри Self-Attention:** все позиции (Bidirectional) или только предыдущие и текущая (Causal).

Поэтому Bidirectional, Causal и Cross-Attention — не три взаимоисключающих вида. Первые два описывают маску доступа в Self-Attention, а Cross-Attention — взаимодействие двух последовательностей.

## 2. Основа: Query, Key и Value

Для каждого входного представления вычисляются три вектора:

- **Query (Q)** — какой контекст ищет текущая позиция;
- **Key (K)** — по каким признакам другие позиции могут быть найдены;
- **Value (V)** — какую информацию позиция передаёт другим позициям.

Они получаются линейными преобразованиями входных представлений:

$$
Q = XW_Q, \quad K = XW_K, \quad V = XW_V
$$

Затем вычисляется сходство Query с Key, оценки масштабируются, преобразуются в веса через Softmax и используются для взвешенной суммы Value:

$$
Attention(Q,K,V) =
softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

Здесь $d_k$ — размерность Key-векторов. Если применяется маска, она добавляется к оценкам до Softmax:

$$
Attention(Q,K,V) =
softmax\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V
$$

В запрещённых позициях маски $M$ обычно содержит $-\infty$, поэтому после Softmax их вес становится нулевым.

## 3. Bidirectional Self-Attention

**Bidirectional Self-Attention** позволяет каждой позиции учитывать все позиции входной последовательности — и слева, и справа от себя.

Например, при интерпретации местоимения в предложении полезен как предшествующий, так и последующий контекст.

Для четырёх токенов матрица доступности выглядит так:

$$
\begin{bmatrix}
1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1
\end{bmatrix}
$$

Единица означает, что внимание к соответствующей позиции разрешено.

### Где применяется

Типичный пример — **BERT** (Bidirectional Encoder Representations from Transformers). Его Encoder использует двунаправленный Self-Attention: при формировании представления токена модель может учитывать контекст с обеих сторон.

Это полезно для задач понимания текста:
- классификация;
- анализ тональности;
- извлечение сущностей;
- поиск и сопоставление текстов;
- получение контекстных представлений.

**Важно:** Bidirectional описывает доступный контекст, а не то, что информация буквально проходит по сети в двух последовательных направлениях, как в BiLSTM.

## 4. Causal (Masked) Self-Attention

**Causal Self-Attention** ограничивает доступ каждой позиции текущей и предыдущими позициями. Токен не может учитывать будущие токены.

Это необходимо для авторегрессионной генерации: при обучении модель должна предсказывать следующий токен, не получая информацию о правильном ответе из будущего.

Для четырёх токенов матрица доступности:

$$
\begin{bmatrix}
1 & 0 & 0 & 0 \\
1 & 1 & 0 & 0 \\
1 & 1 & 1 & 0 \\
1 & 1 & 1 & 1
\end{bmatrix}
$$

Нули соответствуют будущим позициям. Маска применяется к attention scores до Softmax.

Типичный пример — **GPT** и другие autoregressive decoder-only модели.

Процесс генерации:
1. Модель получает prompt.
2. Обрабатывает доступные токены с causal mask.
3. Вычисляет logits следующего токена.
4. Выбирает токен согласно стратегии decoding.
5. Добавляет его к последовательности и повторяет процесс.

Вероятностная формулировка:

$$
P(x_t \mid x_1, x_2, \ldots, x_{t-1})
$$

Если бы GPT при обучении мог смотреть на будущие токены, он получал бы доступ к информации, которую должен предсказать. Это создало бы утечку целевого ответа (target leakage) и нарушило бы авторегрессионную постановку.

## 5. Cross-Attention

**Cross-Attention** позволяет одной последовательности получать информацию из другой.

В классическом Encoder–Decoder Transformer:
- Encoder обрабатывает исходную последовательность и выдаёт представления.
- Decoder генерирует выходную последовательность.
- Cross-Attention в Decoder обращается к представлениям Encoder.

Главное отличие от Self-Attention — источники Q и K/V разные:

$$
Q = X_{decoder}W_Q
$$

$$
K = X_{encoder}W_K, \quad V = X_{encoder}W_V
$$

$$
CrossAttention =
softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

То есть Query поступает от текущего состояния Decoder, а Key и Value — от выходов Encoder.

### Пример: машинный перевод

Encoder формирует представления исходных токенов. Decoder генерирует перевод и на каждом шаге может через Cross-Attention обращаться к разным частям представления исходного предложения.

\`\`\`text
Исходный текст
      |
      v
   Encoder
      |
      | Encoder hidden states (K, V)
      v
  Cross-Attention <--- Decoder states (Q)
      ^                       |
      |                       v
      +------------------- Decoder
                              |
                              v
                       Выходной текст
\`\`\`

Cross-Attention помогает Decoder выбирать, какая информация из исходной последовательности важна для текущего генерируемого токена.

Применяется в классическом Encoder–Decoder Transformer, машинном переводе, text-to-text моделях и некоторых мультимодальных архитектурах.

**Важно:** Cross-Attention — не синоним RAG. RAG обычно передаёт найденный текст в контекст LLM; это само по себе не означает, что внутри модели используется отдельный Cross-Attention к векторной базе.

## 6. Сравнение архитектур

| Архитектура | Основной механизм | Доступный контекст |
|---|---|---|
| Encoder-only (BERT) | Bidirectional Self-Attention | Все позиции входной последовательности |
| Decoder-only (GPT) | Causal Self-Attention | Предыдущие и текущая позиции |
| Encoder–Decoder (оригинальный Transformer, T5) | Encoder Self-Attention + Decoder Causal Self-Attention + Cross-Attention | Encoder видит вход; Decoder видит доступный выходной контекст и обращается к Encoder |

Схема классического Encoder–Decoder:

\`\`\`text
                 INPUT
                   |
                   v
          Encoder Self-Attention
                   |
                   v
          Encoder representations
                   |
                   | K, V
                   v
Decoder input -> Masked Self-Attention
                   |
                   v
              Cross-Attention
                   |
                   v
             Feed-Forward
                   |
                   v
             Output tokens
\`\`\`

В GPT-подобном Decoder-only Transformer отдельного Encoder и соответствующего Cross-Attention нет: блоки используют Causal Self-Attention и Feed-Forward Network.

## 7. Self-Attention и Cross-Attention

| Критерий | Self-Attention | Cross-Attention |
|---|---|---|
| Источник Query | Одна последовательность | Одна последовательность |
| Источник Key | Та же последовательность | Другая последовательность |
| Источник Value | Та же последовательность | Другая последовательность |
| Назначение | Связать элементы внутри последовательности | Получить информацию из другого представления |

Bidirectional и Causal — варианты Self-Attention с разными правилами доступа к позициям. Cross-Attention определяется тем, что Q и K/V берутся из разных последовательностей.

## 8. Multi-Head Attention — отдельное измерение

Multi-Head Attention — способ выполнить несколько attention-операций параллельно с разными обучаемыми проекциями Q, K и V, а затем объединить результаты.

$$
head_i = Attention(QW_i^Q, KW_i^K, VW_i^V)
$$

$$
MultiHead(Q,K,V) =
Concat(head_1, \ldots, head_h)W^O
$$

Multi-Head может использоваться и в Self-Attention, и в Cross-Attention. Self-Attention при этом может быть bidirectional или causal.

Не следует утверждать, что каждая голова гарантированно отвечает за конкретную функцию: специализация голов не задаётся жёстко и зависит от обучения.

## 9. Вычислительная сложность

В стандартном dense Self-Attention матрица attention scores имеет размер $S \times S$, где $S$ — длина последовательности. Поэтому сложность по длине последовательности квадратичная:

$$
O(S^2 \cdot d)
$$

где $d$ — размерность представления.

- Bidirectional Self-Attention учитывает все пары позиций.
- Causal Self-Attention запрещает часть пар, но стандартная реализация обычно всё равно оперирует матрицей порядка $S^2$.
- Cross-Attention между последовательностями длины $S_q$ и $S_k$ имеет матрицу scores размера $S_q \times S_k$.

FlashAttention и другие efficient attention методы оптимизируют вычисления и работу с памятью, но не обязательно меняют семантику доступа к контексту.

## 10. Типичные ошибки

1. **«Encoder — это Bidirectional Attention, а Decoder — Causal Attention».** Это полезное упрощение для стандартных BERT/GPT, но не универсальное определение. Encoder и Decoder — роли частей архитектуры; маски описывают механизм доступа к позициям.
2. **«Cross-Attention — разновидность Self-Attention».** Нет. При Cross-Attention Q и K/V берутся из разных последовательностей.
3. **«GPT вообще не анализирует вход».** Анализирует, но через Causal Self-Attention.
4. **«Bidirectional Attention всегда лучше».** Нет. Выбор зависит от задачи. Для авторегрессионного предсказания необходима причинная маска.
5. **«Cross-Attention — это RAG».** Нет. RAG — системный паттерн поиска и передачи внешнего контекста; Cross-Attention — внутренний механизм нейросети.

## 11. Как ответить на собеседовании

**Вопрос: Какие основные виды Attention используются в Transformer?**

В первую очередь я бы разделил Self-Attention и Cross-Attention. В Self-Attention Query, Key и Value формируются из одной последовательности. В Cross-Attention Query берётся из одной последовательности, а Key и Value — из другой.

Self-Attention может быть двунаправленным (Bidirectional), когда позиция видит весь доступный вход, или причинным (Causal), когда позиция видит только предыдущие и текущую позиции. Bidirectional Self-Attention характерен для Encoder-only моделей вроде BERT. Causal Self-Attention используется в autoregressive Decoder-only моделях вроде GPT. В классическом Encoder–Decoder Transformer Decoder также использует Cross-Attention к выходам Encoder.

**Вопрос: Почему GPT использует Causal Attention?**

GPT обучается авторегрессионно предсказывать следующий токен. Если разрешить модели смотреть на будущие токены, возникнет утечка целевой информации. Causal mask запрещает такое внимание.

**Вопрос: Используется ли Cross-Attention в GPT?**

В стандартной decoder-only архитектуре GPT отдельного Encoder нет, поэтому классического Cross-Attention к Encoder representations тоже нет. Основной механизм взаимодействия токенов — Causal Self-Attention. Однако существуют другие decoder-only и мультимодальные архитектуры с дополнительными источниками контекста и cross-attention-подобными блоками.

## 12. Вопросы для самопроверки

1. Чем Self-Attention отличается от Cross-Attention?
2. Почему BERT может учитывать токены справа от текущего?
3. Почему GPT не должен видеть будущие токены при авторегрессионном обучении?
4. Как устроена causal mask для последовательности из пяти токенов?
5. Откуда берутся Q, K и V в Cross-Attention?
6. Использует ли GPT Cross-Attention к отдельному Encoder?
7. Может ли Multi-Head Attention быть causal и cross-attention?
8. Почему Cross-Attention между двумя последовательностями зависит от длин обеих последовательностей?
9. Почему RAG не означает автоматически, что модель использует Cross-Attention?

## 13. Источники

- Vaswani et al., *Attention Is All You Need* (2017): https://arxiv.org/abs/1706.03762
- Devlin et al., *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding* (2018): https://arxiv.org/abs/1810.04805
- Raffel et al., *Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer* (T5, 2019): https://arxiv.org/abs/1910.10683
- Hugging Face Transformers documentation: https://huggingface.co/docs/transformers/

---

**Ключевая мысль:** Bidirectional и Causal определяют, какие позиции доступны внутри Self-Attention. Cross-Attention определяет, что запрос (Q) обращается к другой последовательности через её Key и Value (K, V). Multi-Head — способ выполнять несколько таких операций параллельно.
