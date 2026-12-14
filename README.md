[![Софья Демченко · Аналитика данных и машинное обучение. На графике — месячные продажи Online Retail с декабря 2010 по ноябрь 2011 года.](./portfolio.png)](https://github.com/Sochachka/online-retail-sql-analytics)

Учусь на втором курсе СПбГУТ по направлению «Информатика и вычислительная техника». Работаю с данными в Python и SQL, обучаю модели и пишу автотесты.

**Ищу стажировку в Python-разработке и автоматизации** · Санкт-Петербург или удалённо

## Главный проект · [Прогноз повторных покупок](https://github.com/Sochachka/retail-repeat-purchase)

Как выбрать 300 клиентов для ежемесячной CRM-кампании? Я собрала SQL-витрину из истории покупок, сравнила три модели и сделала интерактивный планировщик, в котором можно менять лимит контактов.

На двух отложенных месяцах в списках модели купили снова **78,0%** клиентов. При отборе по частоте и давности покупок — **73,8%**. Чтобы проверить влияние самой рассылки, я спроектировала эксперимент с контрольной группой.

[Планировщик](https://github.com/Sochachka/retail-repeat-purchase/blob/main/results/planner.html) · [Бизнес-требования](https://github.com/Sochachka/retail-repeat-purchase/blob/main/business.md) · [SQL](https://github.com/Sochachka/retail-repeat-purchase/blob/main/snapshot.sql) · [9 автотестов](https://github.com/Sochachka/retail-repeat-purchase/blob/main/test_project.py)

## Машинное обучение

| Проект | Что получилось |
| :--- | :--- |
| [Киноклуб](https://github.com/Sochachka/movielens-recommender) | Рекомендации фильмов на MovieLens. EASE улучшила NDCG@10 на **24,6%** у зрителей с пятью и более высокими оценками и на **3,7%** по всей тестовой группе. Есть демо и Flask API. |
| [Волатильность S&P 500](https://github.com/Sochachka/sp500-volatility-forecast) | Недельный прогноз на основе истории индекса и VIX. За **104 недели** средняя абсолютная ошибка составила 4,59 п. п. против 5,74 у базового метода. |
| [Спрос на велопрокат](https://github.com/Sochachka/bike-demand-forecast) | Прогноз на 24 часа вперёд. На тесте бустинг снизил MAE на **21,2%** относительно четырёхнедельной медианы. Отдельно проверила интервалы прогноза в часы пик. |

## Анализ данных

| Проект | Что исследовала |
| :--- | :--- |
| [Продажи и удержание](https://github.com/Sochachka/online-retail-sql-analytics) | На **541 909 строках** счетов разобрала продажи и поведение когорт. На один товар пришлось 25,4% суммы товарных отмен. |
| [Качество воздуха в Пекине](https://github.com/Sochachka/beijing-air-quality-analysis) | Сравнила концентрации PM2.5 на **12 станциях** за одинаковые месяцы 2014 и 2016 годов с учётом пропусков в измерениях. |

## Бизнес-анализ и тестирование

| Проект | Что можно посмотреть |
| :--- | :--- |
| [Частичные возвраты](https://github.com/Sochachka/retail-returns-business-analysis) | Схема процесса от заявки до выплаты, правила округления, защита от двойной выплаты и критерии приёмки. |
| [Пополнение станций велопроката](https://github.com/Sochachka/bike-redistribution-business-analysis) | Требования к системе диспетчера, диаграмма состояний задания и метрики пилота. |
| [Тестирование API бронирования](https://github.com/Sochachka/reservation-api-qa) | Локальный HTTP-стенд и **8 автотестов** на граничные значения, повторные запросы и одновременное бронирование. |
| [Качество данных Online Retail](https://github.com/Sochachka/retail-data-quality-qa) | Проверки шести CSV-витрин, сверка выручки по странам и месяцам, негативные тесты на копиях данных. |

<details>
<summary><strong>Ещё проекты · Python, Flask, C++ и Qiskit</strong></summary>

- [Планировщик задач для небольшой компании](https://github.com/Sochachka/An-application-for-automating-tasks-in-a-small-company) — клиент-серверное приложение на Python для назначения задач и отслеживания их выполнения.
- [Веб-решатель уравнений](https://github.com/Sochachka/Web-applications-for-calculating-x-to-the-5th-power-a-polynomial) — командный проект на Flask для поиска корней уравнений.
- [Квантовые вычисления на Python](https://github.com/Sochachka/quantum-computing-labs) — симуляции на Qiskit, преобразование Фурье и визуализация результатов.
- [Dacha Planner](https://github.com/Sochachka/dacha-planner) — расчёт материалов и строительной сметы на C++17.
- [Chess Sync](https://github.com/Sochachka/chess-sync) — многопоточная симуляция партий и сбор метрик процесса через PowerShell.

</details>
