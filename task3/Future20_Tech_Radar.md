# Будущее 2.0 — Технический радар

## Легенда колец
- **Adopt** — применять повсеместно
- **Trial** — пилоты/ограниченное внедрение
- **Assess** — изучаем/оцениваем
- **Hold** — не использовать для нового

## Радар (таблица)

| Квадрант | Кольцо | Элемент | Комментарий |
|---|---|---|---|
| Techniques | Adopt | Domain‑Driven Design (DDD) | Доменные границы, контракты данных |
| Techniques | Adopt | Data Contracts & SLO | Контроль свежести/качества |
| Techniques | Trial | Data Mesh (элементы) | Доменные дата‑продукты |
| Techniques | Adopt | CDC/Incremental ELT | Ускорение пайплайнов |
| Techniques | Trial | Feature Store | Поддержка ИИ‑сервисов |
| Techniques | Assess | Event Sourcing (точечно) | Для критичных журналов |
| Platforms | Adopt | Kafka (событийная шина) | Единый транспорт событий |
| Platforms | Adopt | Lakehouse (объектное хранилище + Iceberg/Delta) | Сырые/очищенные/продукты |
| Platforms | Trial | Spark/Trino | Обработка батч/интерактив |
| Platforms | Trial | Flink | Стрим‑процессинг |
| Platforms | Trial | OpenMetadata/DataHub | Каталог/линейка |
| Platforms | Trial | Apache Ranger | Политики доступа |
| Platforms | Assess | Feast | Фичестор |
| Tools | Adopt | dbt (SQL‑трансформации) | Стандартизация ELT |
| Tools | Adopt | Power BI (и/или Superset) | BI и семантический слой |
| Tools | Trial | Airflow/Prefect | Оркестрация |
| Tools | Hold | PowerBuilder | Не использовать в новом |
| Tools | Hold | ETL внутри DWH | Перенос в платформу данных |
| Languages/Frameworks | Adopt | Python, Go, Java | Бэкенд, ML и финтех |
| Languages/Frameworks | Trial | Kotlin | Точечно для сервисов |
| Languages/Frameworks | Assess | Rust | Высоконагруженные утилиты |
| Legacy | Hold | SQL Server 2008 | Только как источник |
| Legacy | Hold | Apache Camel как «центральная шина» | Оставить как шлюз совместимости |