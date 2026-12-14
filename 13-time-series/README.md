# Time Series — временные ряды

- **Статус:** EXPLORING
- **Категория:** Machine Learning / Statistics / Forecasting
- **Назначение:** систематизированное изучение анализа временных рядов, прогнозирования, моделей, оценки качества и production-практик.

## 1. Что такое временной ряд

Временной ряд — набор наблюдений, индексированных временем и обычно упорядоченных по моменту измерения. Наблюдение может быть скалярным, векторным или многомерным.

Примеры: спрос по дням, транзакции по минутам, температура по часам, загрузка CPU, цена актива, количество публикаций и динамика измеряемой вероятности.

Временной порядок — часть структуры данных. Случайное перемешивание наблюдений при разделении на train/test обычно недопустимо: оно может привести к утечке информации из будущего.

## 2. Time Series — не только ML

Область объединяет несколько дисциплин:

| Область | Основной фокус |
|---|---|
| Time Series Analysis | Статистические свойства и структура временного ряда |
| Time Series Statistics | Вероятностные модели, зависимости, оценивание параметров |
| Time Series Forecasting | Прогноз будущих значений и распределений |
| Time Series Machine Learning | Обучаемые ML-модели для последовательностей |
| Deep Learning for Time Series | Нейросетевые архитектуры для временных данных |
| Signal Processing | Частотный анализ, фильтрация, преобразования сигналов |
| Sequential / Online Learning | Обучение и обновление моделей по поступающему потоку данных |

Не всякий анализ временного ряда является ML. ARIMA, например, относится прежде всего к статистическому моделированию; границы между статистикой и ML на практике пересекаются.

## 3. Карта задач

- **Forecasting:** прогноз одного или нескольких будущих значений.
- **Classification:** присвоение класса всей последовательности или её фрагменту.
- **Regression:** оценка числовой характеристики по временной истории.
- **Anomaly Detection:** обнаружение необычных наблюдений или паттернов.
- **Change Point Detection:** обнаружение изменения статистического режима.
- **Segmentation:** разбиение последовательности на однородные участки.
- **Imputation:** восстановление пропущенных значений.
- **Representation Learning:** получение признакового представления последовательности.
- **Causal / Intervention Analysis:** исследование эффектов воздействий с учётом временной структуры.

## 4. Основные понятия

- Observation, timestamp, frequency, sampling interval.
- Trend, seasonality, cycle, residual/noise.
- Lag, lead, horizon, window.
- Autocorrelation и partial autocorrelation.
- Stationarity, differencing, decomposition.
- White noise, drift, structural break.
- Univariate и multivariate series.
- Regular и irregular time series.
- Exogenous и endogenous variables.
- Forecast origin, target time, information set.

## 5. Основные семейства методов

| Семейство | Примеры | Когда рассматривать |
|---|---|---|
| Наивные baseline | Last value, seasonal naive, drift | Обязательная отправная точка |
| Экспоненциальное сглаживание | SES, Holt, Holt-Winters, ETS | Уровень, тренд, сезонность |
| Статистические модели | AR, MA, ARMA, ARIMA, SARIMA, VAR | Интерпретируемая структура зависимостей |
| Волатильность | ARCH, GARCH | Условная дисперсия и меняющаяся волатильность |
| ML на табличных признаках | Linear/Ridge, Random Forest, XGBoost, LightGBM | Лаги, rolling features, календарные и внешние признаки |
| Deep Learning | RNN, LSTM, GRU, TCN, Transformer, N-BEATS | Сложные нелинейные и многомерные зависимости |
| Foundation models | Предобученные модели временных рядов | Перенос знаний и zero/few-shot сценарии; качество проверяется на целевом домене |

## 6. Типовой workflow

1. Определить объект прогноза, target, частоту, горизонт и момент принятия решения.
2. Проверить временные метки, дубликаты, пропуски, timezone и корректность частоты.
3. Зафиксировать доступность каждого признака на момент прогноза.
4. Провести EDA: график, распределение, сезонность, тренд, ACF/PACF, пропуски и выбросы.
5. Построить простые baseline-модели.
6. Выбрать validation scheme, соответствующую реальному сценарию.
7. Обучить несколько классов моделей и сравнить их с baseline.
8. Оценить ошибки по горизонтам, сегментам и временным периодам.
9. Для вероятностного прогноза проверить калибровку и coverage интервалов.
10. Выполнить backtesting, error analysis и оценку операционной стоимости.
11. Развернуть pipeline, логировать прогнозы и фактические значения.
12. Мониторить качество, дрейф, пропуски и изменение режима; определить политику переобучения.

## 7. Ключевые риски

- **Temporal leakage:** использование признака, который в реальности ещё не был доступен.
- **Random split:** случайное разбиение, нарушающее временной порядок.
- **Look-ahead bias:** вычисление признаков с использованием будущих наблюдений.
- **Target leakage:** target или его производные попадают в признаки.
- **Survivorship / selection bias:** история содержит только сохранившиеся объекты.
- **Non-stationarity / concept drift:** процесс меняется со временем.
- **Irregular sampling:** интервалы между наблюдениями неодинаковы.
- **Data revisions:** исторические значения пересматриваются задним числом.
- **Regime change:** прежняя зависимость перестаёт работать.

## 8. Структура материалов

- [Основы временных рядов](time-series-fundamentals.md)
- [Статистические модели](statistical-models.md)
- [ML-модели](machine-learning-models.md)
- [Deep Learning-модели](deep-learning-models.md)
- [Forecasting](forecasting.md)
- [Probabilistic Forecasting](probabilistic-forecasting.md)
- [Evaluation и Validation](evaluation-and-validation.md)
- [Anomaly Detection и Change Point Detection](anomaly-detection.md)

## 9. Практические результаты обучения

По итогам изучения желательно уметь:
- построить корректный временной train/validation/test split;
- создать seasonal-naive baseline;
- обучить и сравнить ARIMA/ETS и градиентный бустинг с lag features;
- выполнить rolling-origin backtesting;
- объяснить различие point и probabilistic forecast;
- оценить calibration и prediction interval coverage;
- обнаружить temporal leakage;
- спроектировать production pipeline мониторинга прогнозов.

## 10. Вопросы для собеседования

1. Чем временной ряд отличается от обычной табличной выборки?
2. Что такое stationarity и почему она важна?
3. В чём разница между ACF и PACF?
4. Когда использовать ARIMA, ETS или градиентный бустинг?
5. Почему random train/test split опасен?
6. Что такое rolling-origin evaluation?
7. Чем prediction interval отличается от confidence interval?
8. Как измерять качество многогоризонтного прогноза?
9. Что делать при concept drift?
10. Как избежать leakage при создании lag и rolling features?

## Источники

- Hyndman & Athanasopoulos, *Forecasting: Principles and Practice*: https://otexts.com/fpp3/
- scikit-learn, Time-related feature engineering: https://scikit-learn.org/stable/auto_examples/applications/plot_time_series_lagged_features.html
- Nixtla, MLForecast documentation: https://nixtlaverse.nixtla.io/mlforecast/
- Darts documentation: https://unit8co.github.io/darts/
