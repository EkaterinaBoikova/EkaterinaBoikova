# Стриминговый сервис Otium | Постановка задачи на разработку REST API

Проект: проектирование функции сортировки фильмов и сериалов по рейтингу зрителей и кинокритиков в разделе «Библиотека» стримингового сервиса **Otium**.

---

## 🎯 Описание проекта

К команде разработки обратился стриминговый сервис **Otium**. В сервисе уже реализована фильтрация по эксклюзивному контенту, следующая бизнес-задача — дать пользователю возможность сортировать объединённый каталог фильмов и сериалов в разделе «Библиотека» по оценке зрителей и/или оценке кинокритиков.

**Моя цель как системного аналитика** — проанализировать требования заказчика, провести аудит существующих контрактов API, спроектировать межсервисное взаимодействие и оформить техническое задание для backend-разработки без изменения клиент-серверной архитектуры.

---

## 🔍 Исследуемый набор данных и архитектура API

С помощью **Swagger UI** и тестовых запросов на mock-сервер в **Postman** были проанализированы три микросервиса платформы:

* **Web Server API** — агрегирующий сервис, который объединяет фильмы и сериалы для клиентского приложения (`GET /content/list`).
* **Films Server API** — сервис каталога фильмов (`GET /films/list`, `GET /films`).
* **Series Server API** — сервис каталога сериалов (`GET /series/list`, `GET /series`).

**Результаты аудита контрактов:**
1. В ответах `Films Server` и `Series Server` уже передаётся пользовательский рейтинг (`rating`), но отсутствует рейтинг кинокритиков (`criticsRating`).
2. В агрегирующем методе `GET /content/list` отсутствуют query-параметры для выбора поля и направления сортировки.
3. Для части контента оценка критиков не заполнена (`null`), поэтому требуется единое правило сортировки таких записей.

---

## 🛠 Выполненные задачи и решения

1. **Анализ требований:** по итогам интервью с представителем заказчика зафиксированы сценарии сортировки объединённой выдачи по двум метрикам (`rating` и `criticsRating`) по возрастанию (`asc`) и убыванию (`desc`).
2. **Моделирование взаимодействия (UML Sequence):** построена диаграмма последовательности от запроса пользователя в UI Otium до параллельных обращений Web Server к Films Server и Series Server, объединения данных, сортировки и отображения карточек.
3. **Спецификация доработок REST API:**
   * В контракты `Films Server` и `Series Server` добавлено поле `criticsRating` (`float`, nullable).
   * В `GET /content/list` добавлены параметры `sortBy` (`rating` | `criticsRating`) и `direction` (`asc` | `desc`), валидация входных значений (ошибка `400 Bad Request`) и правило размещения элементов со значением `null` в конце списка.

---

## ⏱ Диаграмма последовательности (Sequence Diagram)

```mermaid
sequenceDiagram
    actor User
    participant UI as UI Otium
    participant Web as Web Server
    participant Films as Films Server
    participant DB_F as DB Films
    participant Series as Series Server
    participant DB_S as DB Series

    User->>+UI: Request content list with filters and sort
    UI->>+Web: GET /content/list?sortBy=...&direction=...

    par Parallel requests
        Web->>+Films: GET /films/list
        Films->>+DB_F: SELECT * FROM films
        DB_F-->>-Films: Films data (rating, criticsRating)
        Films-->>-Web: Films list
    and
        Web->>+Series: GET /series/list
        Series->>+DB_S: SELECT * FROM series
        DB_S-->>-Series: Series data (rating, criticsRating)
        Series-->>-Web: Series list
    end

    Web->>Web: Merge lists and apply genre filter

    alt sortBy = rating
        Web->>Web: Sort by user rating
    else sortBy = criticsRating
        Web->>Web: Sort by criticsRating (nulls last)
    end

    Web-->>-UI: Sorted content list (200 OK)
    UI-->>-User: Display cards with both ratings
```

---

## 📂 Состав артефактов в этой папке

* 📄 [Спецификация доработок REST API (ТЗ на разработку)](./api_spec.md)
* 🧩 [Диаграмма компонентов сервиса Otium](./components.png)

---

## 🚀 Планы по дальнейшему развитию

* Реализовать в UI «Библиотеки» выбор параметра и направления сортировки, а также вывод обоих рейтингов на карточке контента.
* Добавить пагинацию объединённого списка `GET /content/list` для корректной работы на больших объёмах каталога.
* Согласовать совместную работу новой сортировки с существующими фильтрами (по жанрам и эксклюзивному контенту).
* Покрыть новые query-параметры `sortBy` и `direction` автотестами, включая проверку кода `400` при передаче невалидных значений.
