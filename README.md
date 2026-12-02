# Управление ИТ-продуктами

Репозиторий содержит результаты выполнения сквозного учебного проекта по дисциплине «Управление ИТ-продуктами».

## Сведения о проекте

| Параметр | Значение |
|---|---|
| Название продукта | Sansara |
| Краткое название | Snsr |
| Команда | 403 |
| Учебная группа | 15.27Д-ИСТ04/25б |
| Семестр | 3 |
| Преподаватель | Мамонов Вадим Григорьевич |

## Проблема и решение

### Проблема

У компаний после проектов, изменений спецификации и закупок с запасом остаются пригодные материалы на складе: деньги уже потрачены, место занято, учёт ведётся в Excel, 1С или ERP отдельно от закупочных заявок других компаний. Продавец вынужден вручную готовить объявления и уточнять характеристики; покупателю проще обратиться к привычному поставщику, чем искать небольшую партию с неизвестным состоянием и сроком. Существующие каталоги и торги неликвидов не сопоставляют автоматически складской остаток одной стороны с будущей закупочной потребностью другой.

### Целевая аудитория

На старте — строительные, инженерные и электромонтажные компании в одном регионе (пилот: Москва и Московская область). Пять категорий MVP в одной производственно-строительной сфере: **кабель и провод**, **электрощитовое оборудование и автоматика**, **трубы**, **фитинги и соединения**, **крепёж**. Без скоропорта, химии и сложной б/у экспертизы на первом этапе.

### Продуктовое решение

B2B-платформа Sansara загружает остатки и закупочные потребности из Excel/CSV и (позже) 1С/ERP, нормализует номенклатуру, находит совпадения (matching с AI и жёсткими фильтрами), показывает экономию с учётом доставки и помогает закрыть сделку с подтверждением обеих сторон. Ценность: остаток одной компании становится закупкой другой до заказа у обычного поставщика.

## Внешние материалы

### Тематические доски

| Артефакт | Ссылка на доску Unidraw | Файл с пояснением |
|---|---|---|
| Карта пути клиента (CJM) | [ссылка](https://unidraw.io/app/board/988e17100a7f56bf60ca?allow_guest=true) | [`docs/02_user_research/customer_journey_map.md`](docs/02_user_research/customer_journey_map.md) |
| Исследование рынка и конкурентов | [ссылка](https://unidraw.io/app/board/a5f3fca1e48bcb4e6a6d?allow_guest=true) | [`docs/01_product_discovery/competitor_analysis.md`](docs/01_product_discovery/competitor_analysis.md) |
| Продуктовая стратегия и roadmap | [ссылка](https://unidraw.io/app/board/f68b046341f71393fd1d?allow_guest=true) | [`docs/03_product_strategy/roadmap.md`](docs/03_product_strategy/roadmap.md) |
| Backlog и приоритизация | [ссылка](https://unidraw.io/app/board/5bbdadd8a01110d6cc5a?allow_guest=true) | [`docs/04_mvp_and_backlog/product_backlog.md`](docs/04_mvp_and_backlog/product_backlog.md) |
| Прототип MVP | [ссылка](https://unidraw.io/app/board/beb6977eb0aac20e114b?allow_guest=true) | [`docs/04_mvp_and_backlog/mvp_scope.md`](docs/04_mvp_and_backlog/mvp_scope.md) |
| AI/ML и архитектура | [ссылка](https://unidraw.io/app/board/c319dafa022b7a2c98a9?allow_guest=true) | [`docs/06_ai_product/ai_solution_concept.md`](docs/06_ai_product/ai_solution_concept.md) |
| Метрики и аналитическая панель | [ссылка](https://unidraw.io/app/board/897320906af94565fc8f?allow_guest=true) | [`docs/07_analytics/kpi_dashboard.md`](docs/07_analytics/kpi_dashboard.md) |

## Состав команды

| Участник | Роль | Вклад |
|---|---|---:|
| Лебединцев Кирилл Иванович | Product Owner / координатор | 25% |
| Щипунов Дмитрий Владимирович | Product Analyst / UX | 25% |
| Мустафин Денис Димьянович | Business Analyst | 25% |
| Карпов Максим Сергеевич | Tech / Data Analyst | 25% |

Подробнее: [`docs/00_course/team.md`](docs/00_course/team.md).

## Состав репозитория

```text
docs/          Документация и продуктовые артефакты
assignments/   Материалы семинаров 5–10
notebooks/     Jupyter-ноутбуки с расчётами (С10: team_403_metrics.ipynb)
data/          Исходные и обработанные данные (выгрузки из docx, CSV семинаров, таблицы расчётов)
feedback/      Обратная связь и журнал доработок
mvp/           Описание MVP (исполняемый код пока отсутствует)
```

## Основные результаты

- [Продуктовая книга Sansara](docs/08_final/product_book.md) — сводное описание проекта, ссылки на артефакты и ограничения доказательств.

- Проблема и ценностное предложение: [`docs/01_product_discovery/product_vision.md`](docs/01_product_discovery/product_vision.md)
- Исследование пользователей: [`docs/02_user_research/customer_journey_map.md`](docs/02_user_research/customer_journey_map.md)
- Конкурентный анализ: [`docs/01_product_discovery/competitor_analysis.md`](docs/01_product_discovery/competitor_analysis.md)
- MVP и продуктовый backlog: [`docs/04_mvp_and_backlog/mvp_scope.md`](docs/04_mvp_and_backlog/mvp_scope.md)
- Приоритизация: [`docs/04_mvp_and_backlog/prioritization_rice.md`](docs/04_mvp_and_backlog/prioritization_rice.md)
- Roadmap: [`docs/03_product_strategy/roadmap.md`](docs/03_product_strategy/roadmap.md)
- AI/ML и архитектура: [`docs/06_ai_product/ai_solution_concept.md`](docs/06_ai_product/ai_solution_concept.md)
- Продуктовые метрики и панель: [`docs/07_analytics/kpi_dashboard.md`](docs/07_analytics/kpi_dashboard.md)
- [TAM, SAM, SOM и стоимость проблемы](docs/03_product_strategy/market_sizing.md)
- [Тарифная модель пилота и результаты С9](docs/03_product_strategy/pilot_pricing.md)
- [Расчёт семинара 9 в Excel](assignments/S9_403_economic_model.xlsx)
- [Протокол интервью с компаниями](docs/02_user_research/interview_protocol.md)
- Экономическое обоснование: [`docs/03_product_strategy/unit_economics.md`](docs/03_product_strategy/unit_economics.md)
- Семинары 6–8: [план и прототип](assignments/S6_403_sprint_and_prototype.md), [AI Product Canvas](assignments/S7_403_ai_product_canvas.md), [CJM и требования](assignments/S8_403_cjm_and_requirements.md)
- Учебный пример A/B-теста (смоделирован): [`docs/07_analytics/ab_test.md`](docs/07_analytics/ab_test.md)
- Метрики качества ML (семинар 10): ноутбук [`notebooks/team_403_metrics.ipynb`](notebooks/team_403_metrics.ipynb) и выводы для Matching Engine [`docs/07_analytics/ml_metrics.md`](docs/07_analytics/ml_metrics.md). Техническая метрика Sansara — Precision@10; North Star — GMV завершённых сделок

## MVP

- Описание MVP: [`mvp/README.md`](mvp/README.md)
- Обоснование состава MVP: [`docs/04_mvp_and_backlog/mvp_scope.md`](docs/04_mvp_and_backlog/mvp_scope.md)
- Backlog: [`docs/04_mvp_and_backlog/product_backlog.md`](docs/04_mvp_and_backlog/product_backlog.md)

## Источники наполнения репозитория

Тексты перенесены из материалов команды (файлы в `data/raw/`). Официальное название продукта в репозитории — **Sansara** (в исходных docx встречались рабочие имена Circula и DeadStock Match).

- `Circula Business model.docx` → `data/raw/business_model.txt`
- `Circula_technical_architecture.docx` → `data/raw/technical_architecture.txt`
- `mvp.docx` → `data/raw/mvp.txt`
- `Часть Максима.docx` → `data/raw/maxim_part.txt`

Пояснения к доскам: [AI/ML и архитектура](data/raw/06_ai_ml_architecture.docx), [метрики и панель](data/raw/07_metrics_dashboard.docx). Текстовые копии: [`06_board_explanation.txt`](data/raw/06_board_explanation.txt), [`07_board_explanation.txt`](data/raw/07_board_explanation.txt).
