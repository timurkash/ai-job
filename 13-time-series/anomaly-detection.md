# Anomaly Detection и Change Point Detection для временных рядов

## 1. Типы аномалий

- Point anomaly — отдельное необычное наблюдение.
- Contextual anomaly — значение необычно в данном контексте (например, часе или сезоне).
- Collective anomaly — необычен паттерн последовательности, хотя отдельные точки могут выглядеть нормально.

Аномалия не обязательно является ошибкой данных: это может быть реальное событие, требующее реакции.

## 2. Подходы

- Statistical thresholds: z-score, robust z-score, quantiles.
- Seasonal decomposition + residual thresholds.
- Forecasting residuals: аномалия определяется отклонением от ожидаемого значения/распределения.
- ML: Isolation Forest, One-Class SVM, clustering.
- Deep Learning: autoencoders, sequence models.
- Change point detection: CUSUM, Bayesian online change point detection и алгоритмы поиска сегментов.

## 3. Change point vs anomaly

Anomaly detection ищет необычное наблюдение или фрагмент. Change point detection ищет момент, после которого статистические свойства процесса изменились. Постоянный сдвиг уровня может быть одной аномальной точкой в начале и новым режимом далее — это разные операционные интерпретации.

## 4. Оценка качества

Оценка осложняется редкостью событий и задержкой разметки. Использовать precision, recall, F1, PR-AUC, false alarms per unit time, detection delay и event-level metrics. Важно оценивать не только точность отдельных timestamp, но и качество обнаружения эпизодов.

## 5. Production

- учитывать сезонность и контекст;
- разделять data quality alerts и business anomalies;
- подавлять дублирующие уведомления;
- задавать пороги по стоимости false positive/false negative;
- хранить объяснение сигнала и версию детектора;
- мониторить alert volume и detection delay;
- предусмотреть feedback loop от оператора.

## 6. Практика

Сгенерировать ряд с трендом и сезонностью, внедрить точечные аномалии и постоянный сдвиг режима. Сравнить seasonal residual threshold и Isolation Forest; оценить precision/recall и задержку обнаружения.

## Источники

- https://www.statsmodels.org/stable/tsa.html
- https://scikit-learn.org/stable/modules/outlier_detection.html
