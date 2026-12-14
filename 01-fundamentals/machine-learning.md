# Machine Learning — карта задач и инженерная база

- **Статус:** EXPLORING
- **Категория:** Machine Learning
- **Назначение:** систематизировать основные постановки ML-задач, методы, алгоритмы, метрики и полный жизненный цикл ML-систем.
- **Область:** общая теория и инженерная практика; материал не привязан к конкретному продукту или предметной области.

## 1. Что такое Machine Learning

Machine Learning (машинное обучение, ML) — область AI, в которой алгоритм настраивает параметры модели на данных, чтобы выявлять закономерности и обобщать их на ранее не встречавшиеся примеры.

Упрощённая схема:

```text
Данные → постановка задачи → признаки / представление → модель
       → обучение → валидация → оценка → deployment → monitoring
```

Важно различать:
- **Задачу** — что требуется предсказать, оценить, сгруппировать или оптимизировать.
- **Алгоритм обучения** — как модель настраивает параметры.
- **Модель** — полученная функция или вероятностная структура, используемая для inference.
- **Метрику** — как измеряется качество относительно цели.
- **ML-систему** — данные, обучение, модель, serving, мониторинг и процессы обновления.

ML не сводится к нейронным сетям. Для многих задач градиентный бустинг, линейная модель, статистический метод или правило могут быть лучше по стоимости, интерпретируемости и надёжности.

## 2. Основные парадигмы обучения

### 2.1. Supervised Learning — обучение с учителем

Для объектов доступны входные данные и целевые метки/значения.

**Classification — классификация**
- Binary classification: один из двух классов.
- Multiclass classification: один класс из нескольких взаимоисключающих.
- Multilabel classification: несколько меток могут быть истинны одновременно.
- Ordinal classification: классы имеют естественный порядок.

**Regression — регрессия**
- Предсказание непрерывного или числового значения.
- Примеры: цена, спрос, длительность, потребление ресурсов.

**Ranking — ранжирование**
- Упорядочивание объектов по релевантности или полезности.
- Pointwise, pairwise и listwise постановки.
- Примеры: поисковая выдача, рекомендации, приоритизация.

**Forecasting — прогнозирование**
- Предсказание будущих значений или распределений с учётом времени.
- Одношаговый и многошаговый прогноз; univariate и multivariate; point и probabilistic forecast.

### 2.2. Unsupervised Learning — обучение без учителя

Целевые метки заранее не заданы; модель ищет структуру во входных данных.

- **Clustering:** K-Means, DBSCAN, HDBSCAN, hierarchical clustering, Gaussian Mixture Models.
- **Dimensionality Reduction:** PCA, SVD, UMAP, t-SNE, autoencoders.
- **Density Estimation:** оценка плотности распределения данных.
- **Representation Learning:** обучение полезных представлений объектов.
- **Association Discovery:** поиск часто встречающихся сочетаний и правил.

### 2.3. Semi-Supervised Learning

Комбинация небольшого размеченного набора и большого неразмеченного набора. Подходы: pseudo-labeling, consistency regularization, label propagation. Нужно учитывать, что ошибки псевдометок могут усиливаться.

### 2.4. Self-Supervised Learning

Обучающий сигнал строится из самих данных через автоматически сформированную задачу: masked prediction, next-token prediction, contrastive learning. Широко применяется для предварительного обучения языковых, визуальных и мультимодальных моделей.

### 2.5. Reinforcement Learning (RL)

Агент взаимодействует со средой и учится выбирать действия, максимизирующие ожидаемую накопленную награду.

Основные понятия:
- state, observation, action;
- policy;
- reward;
- return и discount factor;
- value function и Q-function;
- exploration vs exploitation;
- environment и episode.

Алгоритмы и семейства: Dynamic Programming, Monte Carlo, Temporal-Difference Learning, Q-Learning, SARSA, DQN, Policy Gradient, Actor-Critic, PPO, SAC.

### 2.6. Transfer Learning и Domain Adaptation

- **Transfer Learning:** перенос знаний из одной задачи или домена в другой.
- **Fine-tuning:** дополнительное обучение предварительно обученной модели.
- **Domain Adaptation:** адаптация к изменению распределения данных между исходным и целевым доменами.
- **Multi-task Learning:** совместное обучение нескольких связанных задач.

## 3. Карта распространённых ML-задач

| Задача | Что делает | Типичный результат |
|---|---|---|
| Classification | Относит объект к классу | Метка и/или вероятности классов |
| Regression | Оценивает числовую величину | Число или распределение |
| Time Series Forecasting | Прогнозирует будущие значения | Траектория или распределение |
| Clustering | Объединяет похожие объекты | Идентификатор кластера |
| Anomaly Detection | Ищет нетипичные наблюдения | Anomaly score / флаг |
| Ranking | Упорядочивает кандидатов | Ранжированный список |
| Recommendation | Подбирает объекты пользователю | Список рекомендаций |
| Information Retrieval | Находит релевантные документы | Набор результатов поиска |
| Similarity Learning | Оценивает близость объектов | Similarity / distance |
| Entity Resolution | Определяет совпадение сущностей | Match / non-match / score |
| Survival Analysis | Моделирует время до события | Survival function / hazard |
| Density Estimation | Оценивает распределение данных | Плотность / log-likelihood |
| Causal Inference | Оценивает причинный эффект | Effect estimate и uncertainty |
| Generative Modeling | Моделирует и генерирует данные | Новый объект / sample |
| Representation Learning | Строит полезное представление | Вектор признаков / embedding |

Одна предметная задача может включать несколько ML-постановок. Например, рекомендательная система часто объединяет retrieval, ranking и прогноз отклика.

## 4. Семейства алгоритмов и моделей

### 4.1. Линейные модели
- Linear Regression, Ridge, Lasso, Elastic Net.
- Logistic Regression.
- Generalized Linear Models.
- Плюсы: быстрые, интерпретируемые, хороший baseline.
- Ограничения: линейная форма связи без feature transformations.

### 4.2. Деревья и ансамбли
- Decision Tree.
- Random Forest, Extra Trees.
- Gradient Boosting.
- XGBoost, LightGBM, CatBoost.
- Плюсы: сильные результаты на табличных данных, работа с нелинейностями и взаимодействиями признаков.
- Ограничения: размер модели, latency, экстраполяция и необходимость корректной валидации.

### 4.3. Методы на расстояниях и ядрах
- k-Nearest Neighbors (k-NN).
- Support Vector Machines (SVM).
- Kernel methods.
- Чувствительны к масштабу признаков, метрике расстояния и размерности.

### 4.4. Вероятностные и статистические модели
- Naive Bayes.
- Bayesian Networks.
- Gaussian Mixture Models.
- Hidden Markov Models.
- State-space models.
- Gaussian Processes.
- Bayesian regression.
- Позволяют явно моделировать вероятности и неопределённость, но требуют аккуратных предположений и оценки параметров.

### 4.5. Нейронные сети и Deep Learning
- MLP / Feed-forward networks.
- CNN.
- RNN, LSTM, GRU.
- Transformers.
- Autoencoders и Variational Autoencoders.
- GAN, Diffusion Models.
- Graph Neural Networks.
- Подробности архитектур рассматриваются в соответствующих разделах базы знаний.

## 5. Качество модели и метрики

Метрика должна соответствовать бизнес-цели, типу ошибки и способу использования результата. Нельзя выбирать метрику только потому, что она популярна.

### 5.1. Classification

- Accuracy: доля правильных ответов; может вводить в заблуждение при дисбалансе классов.
- Precision: доля истинно положительных среди предсказанных положительных.
- Recall: доля найденных положительных среди всех реальных положительных.
- F1: гармоническое среднее Precision и Recall.
- ROC-AUC: качество ранжирования по TPR/FPR при разных порогах.
- PR-AUC / Average Precision: особенно полезны при редком положительном классе.
- Log Loss: качество вероятностных предсказаний.
- Confusion Matrix: структура ошибок.

### 5.2. Regression

- MAE: средняя абсолютная ошибка.
- MSE / RMSE: сильнее штрафуют крупные ошибки.
- R²: доля объяснённой дисперсии относительно baseline среднего.
- MAPE: относительная ошибка; проблемна при нулевых и близких к нулю значениях.
- Pinball Loss: квантильная регрессия.

### 5.3. Clustering

- Silhouette Score.
- Davies–Bouldin Index.
- Calinski–Harabasz Index.
- Adjusted Rand Index и Normalized Mutual Information — когда доступны внешние метки.

Внутренние метрики кластеризации не гарантируют бизнес-полезность найденных групп.

### 5.4. Forecasting и probabilistic prediction

- MAE, RMSE, MASE — для точечных прогнозов.
- Pinball Loss — для квантилей.
- CRPS — для оценки прогнозного распределения.
- Brier Score и Log Loss — для вероятностных событий.
- Calibration curve / reliability diagram — для проверки соответствия прогнозных вероятностей частотам исходов.
- Coverage и width prediction intervals — для интервалов.

Качество ранжирования, точность вероятностей и калибровка — разные свойства. Модель может хорошо ранжировать события, но выдавать некалиброванные вероятности.

## 6. Обучение: базовые понятия

- **Dataset:** набор примеров.
- **Feature:** входная переменная.
- **Target / Label:** целевая переменная или метка.
- **Parameters:** обучаемые параметры модели.
- **Hyperparameters:** настройки алгоритма обучения.
- **Loss function:** функция, которую минимизирует оптимизация.
- **Optimizer:** алгоритм обновления параметров.
- **Epoch:** проход по обучающей выборке.
- **Batch:** часть выборки, обрабатываемая за один шаг.
- **Learning rate:** размер шага оптимизации.
- **Regularization:** ограничение сложности модели.
- **Inference:** применение обученной модели к новым данным.

Типичный цикл:

1. Сформулировать задачу и критерий успеха.
2. Собрать данные и определить единицу наблюдения.
3. Проверить качество, полноту, смещения и права на использование данных.
4. Разделить данные на train, validation и test с учётом природы задачи.
5. Построить простой baseline.
6. Подготовить признаки и preprocessing pipeline.
7. Обучить модель и подобрать гиперпараметры.
8. Выбрать порог или стратегию принятия решений, если это необходимо.
9. Оценить результат на отложенных данных.
10. Провести error analysis и проверить устойчивость.
11. Зафиксировать артефакты, версии данных, кода и модели.
12. Развернуть модель и организовать мониторинг.

## 7. Обобщающая способность и типовые проблемы

### Underfitting и Overfitting

- **Underfitting:** модель недостаточно сложна или недостаточно обучена; плохо работает даже на обучающих данных.
- **Overfitting:** модель запоминает особенности train set и хуже работает на новых данных.
- **Generalization:** способность работать на данных, не участвовавших в обучении.

### Data Leakage

Утечка информации возникает, когда при обучении или выборе модели используется информация, недоступная в момент реального предсказания. Примеры:
- признаки содержат последствия целевого события;
- preprocessing обучен на всём датасете до split;
- временное разделение нарушено;
- дубликаты попали одновременно в train и test.

### Class Imbalance

При редком классе accuracy может быть высокой при бесполезной модели. Используют подходящие метрики, class weights, resampling, threshold tuning и анализ стоимости ошибок. Балансировка должна выполняться только на train-части.

### Distribution Shift

- Covariate shift: меняется распределение входных признаков.
- Label shift: меняется распределение классов.
- Concept drift: меняется зависимость между признаками и целевой переменной.

### Bias и Variance

Bias отражает систематическую ошибку предположений модели; variance — чувствительность результата к конкретной обучающей выборке. Их баланс связан с обобщающей способностью.

## 8. Валидация и экспериментальный дизайн

- Random split — подходит не для всех данных.
- Stratified split — сохраняет доли классов.
- Group split — не допускает пересечения групп между выборками.
- Time-based split — сохраняет временной порядок.
- Cross-validation — повторная оценка на нескольких разбиениях.
- Nested cross-validation — разделяет подбор гиперпараметров и оценку.
- Out-of-time validation — проверка на более позднем временном периоде.

Test set должен оставаться независимым от настройки модели. Если многократно принимать решения по test set, он постепенно превращается в validation set.

Эксперимент должен фиксировать: dataset/version, split, features, code commit, model/config, random seed (если применимо), метрики, артефакты и ограничения.

## 9. Feature Engineering и preprocessing

- Обработка пропусков и некорректных значений.
- Encoding категориальных признаков: one-hot, ordinal, target encoding (с защитой от leakage).
- Scaling и normalization.
- Обработка выбросов.
- Date/time features и календарные признаки.
- Aggregations и взаимодействия признаков.
- Text/image/audio representations.
- Feature selection и оценка важности.

Все преобразования, параметры которых зависят от данных, должны обучаться только на train-части и затем одинаково применяться к validation, test и production.

## 10. Интерпретируемость и объяснимость

- Коэффициенты линейной модели.
- Feature importance деревьев.
- Permutation importance.
- Partial Dependence и ICE.
- SHAP.
- LIME.
- Counterfactual explanations.

Feature importance не доказывает причинность. Объяснения могут быть нестабильны и зависят от метода, данных и корреляций признаков.

## 11. Специализированные направления

- **Probabilistic ML:** моделирование распределений, uncertainty estimation, Bayesian inference, calibration.
- **Time Series ML:** временная зависимость, сезонность, тренд, backtesting.
- **Causal ML:** причинные эффекты, treatment effect estimation, uplift modeling.
- **Graph ML:** обучение на графах, GNN, node/edge/graph prediction.
- **Recommender Systems:** candidate generation, retrieval, ranking, feedback loops.
- **Anomaly Detection:** поиск редких и нетипичных объектов.
- **Survival Analysis:** время до события, censoring, hazard.
- **Generative ML:** генерация новых объектов и моделирование распределений.
- **Federated Learning:** обучение без централизованного объединения исходных данных.
- **Online Learning:** обновление модели по поступающим данным.

## 12. От ML-модели к production ML-системе

Production ML — это не только сериализованный файл модели.

Основные компоненты:
- Data ingestion и data validation.
- Feature pipeline / feature store (если оправдано).
- Training pipeline.
- Experiment tracking.
- Model registry и versioning.
- Batch inference или online serving.
- API / event integration.
- Monitoring данных, модели, инфраструктуры и бизнес-результата.
- Retraining policy и rollback.
- Access control, privacy, lineage и audit.

### Что мониторить

| Слой | Примеры сигналов |
|---|---|
| Data quality | Schema violations, missing values, freshness |
| Data drift | Изменение распределений входных признаков |
| Prediction | Распределение score, доля классов, confidence |
| Model quality | Метрики на размеченных фактических результатах |
| Operations | Latency, throughput, errors, availability |
| Cost | CPU/GPU, memory, storage, inference cost |
| Business | Конверсия, потери, скорость процесса, другие целевые KPI |

Drift не обязательно означает деградацию качества; отсутствие drift также не доказывает, что модель работает хорошо. Для оценки качества нужны ground-truth labels, когда они становятся доступны.

## 13. Как выбирать подход

1. Определить решение, которое будет принято на основе результата модели.
2. Уточнить доступные данные и момент, когда они доступны.
3. Выбрать постановку задачи и целевую переменную.
4. Установить baseline, который можно превзойти.
5. Определить цену false positive, false negative и задержки.
6. Сравнить простые и сложные модели на корректном split.
7. Проверить калибровку, устойчивость, объяснимость и ограничения.
8. Оценить latency, throughput, стоимость и эксплуатационную сложность.
9. Решить, действительно ли ML лучше правил, SQL, статистики или готового API.
10. Зафиксировать критерии допуска модели в production и условия отката.

## 14. Вопросы для самопроверки и собеседования

1. Чем classification отличается от regression?
2. В чём разница между binary, multiclass и multilabel classification?
3. Когда clustering полезен, а когда его результат трудно интерпретировать?
4. Чем supervised learning отличается от self-supervised learning?
5. Что такое loss function и чем она отличается от evaluation metric?
6. Почему accuracy может быть плохой метрикой?
7. Чем ROC-AUC отличается от PR-AUC?
8. Что такое data leakage и как его обнаружить?
9. Как выбрать split для временных и групповых данных?
10. Что такое overfitting и как его уменьшить?
11. Чем bagging отличается от boosting?
12. Когда градиентный бустинг предпочтительнее нейронной сети?
13. Чем point prediction отличается от probabilistic prediction?
14. Что такое calibration и почему она не равна discrimination?
15. Что такое concept drift и как организовать мониторинг?
16. Какие артефакты нужно версионировать в ML pipeline?
17. Как безопасно организовать retraining и rollback?
18. Когда лучше не использовать ML?

## 15. Связанные материалы

- [RNN, LSTM, GRU и CNN](rnn-cnn.md)
- [Transformer](../02-llm/transformer.md)
- [Attention](../02-llm/attention.md)
- [AI Algorithm Map](../07-ai-architecture/ai-algorithm-map.md)
- [MLOps / LLMOps](../06-mlops-llmops/)

## 16. Источники для дальнейшего изучения

- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)
- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course)
- [Dive into Deep Learning](https://d2l.ai/)
- [An Introduction to Statistical Learning](https://www.statlearning.com/)
- [The Elements of Statistical Learning](https://hastie.su.domains/ElemStatLearn/)
- [Forecasting: Principles and Practice](https://otexts.com/fpp3/)

---

**Критерий освоения:** могу самостоятельно сформулировать ML-задачу, выбрать корректную схему данных и валидации, построить baseline, обосновать метрики, сравнить модели, объяснить ограничения и спроектировать безопасную эксплуатацию результата.
