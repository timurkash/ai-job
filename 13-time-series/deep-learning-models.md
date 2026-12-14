# Deep Learning для временных рядов

## 1. Задача

Нейросетевые модели обучают представление последовательности и отображают историю, covariates и контекст на прогноз одного или нескольких будущих значений. Они могут моделировать нелинейные и сложные зависимости, но требуют аккуратной валидации и часто большего объёма данных.

## 2. Архитектуры

- **RNN:** рекуррентная обработка последовательности; базовая архитектура, подвержена проблемам затухающего/взрывающегося градиента.
- **LSTM:** gated recurrent network, рассчитанная на более длинные зависимости.
- **GRU:** более компактный gated recurrent вариант.
- **1D CNN / TCN:** свёртки по временной оси; causal/dilated convolutions дают контролируемое receptive field.
- **Seq2Seq:** encoder-decoder для преобразования истории в будущую последовательность.
- **Transformer:** self-attention для моделирования взаимодействий между временными позициями и признаками.
- **N-BEATS / N-HiTS:** специализированные архитектуры forecasting.
- **Temporal Fusion Transformer:** архитектура для multi-horizon forecasting с различными типами covariates и интерпретируемыми компонентами.
- **Patch-based Transformers:** разбивают последовательность на сегменты/patches для работы с длинной историей.

## 3. Важные инженерные решения

- context length и forecast horizon;
- normalization и inverse transform;
- positional/time encoding;
- static, historical и future-known covariates;
- autoregressive или direct output;
- loss function и probabilistic output head;
- batch construction и masking;
- handling missing values;
- global vs local model;
- model size, latency и inference cost.

## 4. Обучение

Использовать chronological validation, одинаковые forecast origins для сравнения, baseline и регуляризацию. Контролировать overfitting, нестабильность на разных временных отрезках и чувствительность к длине контекста.

## 5. Почему Deep Learning не всегда лучше

- Данные могут быть слишком короткими или шумными.
- Простая сезонная модель может быть сильнее.
- Сложная модель дороже в обучении и эксплуатации.
- Неправильный split создаёт иллюзию качества.
- Distribution shift может обесценить выученные паттерны.

## 6. Практика

Сравнить TCN или LSTM с градиентным бустингом и ETS на одной задаче, одинаковых временных срезах и горизонтах. Сравнить качество, latency, размер модели и устойчивость.

## Источники

- https://pytorch.org/docs/stable/
- https://unit8co.github.io/darts/
- https://nixtlaverse.nixtla.io/neuralforecast/
