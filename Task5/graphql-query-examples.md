# GraphQL Query Examples — client-info

Каждый сценарий делает **один запрос** к `/graphql`
и получает **ровно те поля**, которые нужны.
Ни поля не дублируются, ни не приходит лишних данных.

---

## Сценарий 1 — Оформление полиса ОСАГО

**Потребитель:** web-app (форма заявки ОСАГО)

**Нужно:** ФИО + дата рождения + паспорт + ВУ + ТС + контакт

```graphql
query OsagoApplication($clientId: ID!) {
  client(id: $clientId) {
    firstName
    lastName
    middleName
    birthDate
    inn

    contacts {
      type
      value
      primary
    }

    documents(type: PASSPORT_RF) {
      series
      number
      issuedBy
      issuedDate
      departmentCode
    }

    driverLicenses {
      series
      number
      issuedDate
      expiryDate
      categories
    }

    vehicles {
      brand
      model
      year
      registrationNumber
      vin
      stsCeries
      stsNumber
      diagnosticCardNumber
      diagnosticCardExpiry
    }
  }
}
```

**REST-эквивалент (до GraphQL):** 5 отдельных HTTP-запросов:
`GET /clients/{id}`, `/contacts`, `/documents/passport`, `/driver-licenses`, `/vehicles`

---

## Сценарий 2 — Уведомление об истечении полиса

**Потребитель:** core-app (отправка SMS/email)

**Нужно:** только контактные данные

```graphql
query ClientContacts($clientId: ID!) {
  client(id: $clientId) {
    firstName
    contacts {
      type
      value
      primary
    }
  }
}
```

**REST-эквивалент:** 2 запроса: `GET /clients/{id}` + `GET /clients/{id}/contacts`

---

## Сценарий 3 — Взаиморасчёты с СК (ins-comp-settlement)

**Потребитель:** ins-comp-settlement через core-app

**Нужно:** ФИО + СНИЛС + ИНН + платёжные реквизиты

```graphql
query SettlementClientData($clientId: ID!) {
  client(id: $clientId) {
    firstName
    lastName
    middleName
    snils
    inn
    paymentDetails {
      bankName
      bic
      accountNumber
    }
  }
}
```

---

## Сценарий 4 — Страховая история клиента

**Потребитель:** web-app (личный кабинет)

**Нужно:** активные полисы + транспортные средства

```graphql
query ClientDashboard($clientId: ID!) {
  client(id: $clientId) {
    firstName
    lastName

    vehicles {
      registrationNumber
      brand
      model
      year
    }

    policies {
      type
      number
      status
      startDate
      endDate
      insurer
    }
  }
}
```

---

## Сценарий 5 — Проверка родственников (выгодоприобретатели)

**Потребитель:** core-app (андеррайтинг)

**Нужно:** список родственников с контактами

```graphql
query ClientRelatives($clientId: ID!) {
  client(id: $clientId) {
    relatives {
      relation
      firstName
      lastName
      birthDate
      contacts {
        type
        value
      }
    }
  }
}
```

---

## Сравнение нагрузки: REST vs GraphQL

| Сценарий | Запросов (REST) | Запросов (GraphQL) |
|---|---|---|
| Оформление ОСАГО | 5 | **1** |
| Уведомление | 2 | **1** |
| Взаиморасчёты | 3 | **1** |
| Личный кабинет | 3 | **1** |
| Выгодоприобретатели | 2 | **1** |
| **Итого RPS** | **15** | **5** |

→ Снижение RPS на client-info примерно в **3× в среднем по сценариям**.

---

## Обработка N+1 — DataLoader

Если несколько объектов запрашивают поле `vehicles` или `relatives` для разных клиентов,
наивная реализация выполнит по одному SQL-запросу на каждого клиента (N+1).

Решение — **DataLoader** (батчинг запросов):

```
1-й тик event loop: GraphQL резолвит 3 клиентов, собирает IDs [1, 2, 3]
DataLoader          : SELECT * FROM vehicles WHERE client_id IN (1, 2, 3)
                      → возвращает результат каждому резолверу
```

Вместо 3 SQL-запросов — один батч-запрос. Применяется для:
- `vehicles`, `documents`, `driverLicenses`
- `relatives`, `contacts`, `paymentDetails`
- `policies` (при запросе из нескольких узлов)

---

## Кэширование

GraphQL усложняет HTTP-кэширование (всё идёт через POST /graphql).
Стратегия для client-info:

| Слой | Механизм | TTL |
|---|---|---|
| Поле `client(id)` | **Persisted Queries** + CDN cache по hash | 60 сек |
| Контакты / документы | Response cache в Apollo Server (Redis) | 30 сек |
| ТС, адреса | Response cache | 5 мин |
| Мутации | no-cache | — |

Persisted Queries позволяют использовать GET-запросы с `?hash=…` → CDN кэширует по URL.
