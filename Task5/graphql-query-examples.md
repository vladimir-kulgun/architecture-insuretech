# GraphQL — примеры запросов

Все примеры делают **один запрос** к `POST /graphql`
вместо нескольких `GET`-вызовов к разным REST-ресурсам.

---

## Сценарий 1 — нужны все данные клиента

Например: андеррайтинг перед оформлением полиса.

**REST: 3 последовательных запроса**
```
GET /clients/42
GET /clients/42/documents
GET /clients/42/relatives
```

**GraphQL: 1 запрос**
```graphql
query FullClientProfile($id: ID!) {
  client(id: $id) {
    id
    name
    age
    documents {
      id
      type
      number
      issueDate
      expiryDate
    }
    relatives {
      id
      relationType
      name
      age
    }
  }
}
```

---

## Сценарий 2 — нужны только базовые данные клиента

Например: отобразить имя и возраст в шапке личного кабинета.

**REST: 1 запрос** (здесь REST не хуже)
```
GET /clients/42
```

**GraphQL: 1 запрос, только нужные поля**
```graphql
query ClientHeader($id: ID!) {
  client(id: $id) {
    name
    age
  }
}
```

Сервер не вызывает резолверы `documents` и `relatives` —
избыточной работы нет.

---

## Сценарий 3 — нужны клиент + только документы (без родственников)

Например: проверка документов при выдаче полиса.

**REST: 2 запроса**
```
GET /clients/42
GET /clients/42/documents
```

**GraphQL: 1 запрос**
```graphql
query ClientWithDocuments($id: ID!) {
  client(id: $id) {
    id
    name
    documents {
      type
      number
      expiryDate
    }
  }
}
```

Поле `relatives` не указано → резолвер `GET /relatives` не вызывается.

---

## Сводная таблица: REST vs GraphQL

| Сценарий | Запросов (REST) | Запросов (GraphQL) |
|---|---|---|
| Полный профиль (клиент + документы + родственники) | 3 | **1** |
| Только клиент | 1 | 1 |
| Клиент + документы | 2 | **1** |
| Клиент + родственники | 2 | **1** |

При N сценариях в рамках одной сессии пользователя GraphQL
даёт снижение числа запросов к `client-info` примерно вдвое.

---

## Как GraphQL знает, когда не вызывать резолвер

Каждое вложенное поле (`documents`, `relatives`) имеет собственный
**field resolver**. Если поле не указано в запросе, его резолвер
не выполняется — сервер не делает запрос к базе данных или
вызов к внутреннему REST-эндпоинту.

```
Запрос: { client { name } }
  → resolver: Client.name   ✓  (выполняется)
  → resolver: Client.documents  ✗  (не вызывается)
  → resolver: Client.relatives  ✗  (не вызывается)
```

---

## Маппинг REST → GraphQL резолверов

Каждый резолвер внутри повторно использует логику
существующего REST-обработчика:

| GraphQL-поле | Источник данных |
|---|---|
| `Query.client` | `GET /clients/{id}` |
| `Client.documents` | `GET /clients/{id}/documents` |
| `Client.relatives` | `GET /clients/{id}/relatives` |

Это упрощает миграцию: существующие REST-сервисы не меняются,
GraphQL-слой добавляется поверх как агрегирующая обёртка.
