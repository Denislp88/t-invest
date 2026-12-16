# Заметки по T-Invest API

Всё, что понадобилось, чтобы собрать отчёт: формат запросов, лимиты и места, где данные выглядят не так, как ожидаешь.

## Формат запросов

REST-обёртка над gRPC. Один эндпоинт на метод:

```text
POST https://invest-public-api.tbank.ru/rest/tinkoff.public.invest.api.contract.v1.<Service>/<Method>
Authorization: Bearer t.xxxxxxxx
Content-Type: application/json
```

Тело — JSON по схеме protobuf-сообщения. Ответ — обычный JSON, ошибки приходят с HTTP-кодом и телом вида:

```json
{ "code": 16, "message": "Authentication token is missing or invalid", "description": "40003" }
```

Проверить связность и токен можно любым клиентом:

```bash
curl -s -X POST \
  "https://invest-public-api.tbank.ru/rest/tinkoff.public.invest.api.contract.v1.UsersService/GetAccounts" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Методы, которые использует проект

| Метод | Тело запроса | Что забираем |
| --- | --- | --- |
| `UsersService/GetAccounts` | `{}` | `accounts[].id`, `name`, `type`, `status`, `openedDate` |
| `OperationsService/GetPortfolio` | `{ accountId, currency: "RUB" }` | `positions[]`, `totalAmount*`, `expectedYield`, `dailyYield` |
| `OperationsService/GetPositions` | `{ accountId }` | `money[]` — свободные деньги по валютам |
| `OperationsService/GetOperations` | `{ accountId, from, to, state }` | `operations[]` за период |
| `InstrumentsService/GetBondCoupons` | `{ figi, from, to }` | `events[]` — купонный календарь |
| `InstrumentsService/GetDividends` | `{ figi, from, to }` | `dividends[]` — дивиденды и выплаты фондов |

Даты — RFC 3339 (`2026-12-16T00:00:00Z`). `from`/`to` в `GetOperations` ограничивают период; для календаря купонов `from` — сегодня, `to` — сегодня + горизонт.

## Деньги и количества

`int64` в protobuf JSON сериализуются **строками**, а не числами — `parseInt` без приведения типов даёт `NaN` или склейку строк:

```json
{ "units": "1077", "nano": 200000000 }   // 1 077,20 ₽
```

`MoneyValue` — `{ units, nano }`, где `nano` — миллиардные доли (может быть отрицательным). `Quotation` — та же структура, но для цен. В проекте оба сводятся одной функцией:

```js
const N = v => (v == null || v === "") ? 0 : (typeof v === "number" ? v : parseFloat(v) || 0);
const money = m => m ? +(N(m.units) + N(m.nano) / 1e9).toFixed(4) : null;
```

## Где данные выглядят не так, как ожидаешь

### Свободные деньги приходят двумя разными записями

`GetPortfolio` возвращает рубль как полноценную позицию с `figi = RUB000UTSTOM` и `instrumentType = currency`. `GetPositions` — ту же сумму отдельной строкой в `money[]` (`currency = "rub"`).

Если просуммировать обе, свободные деньги и весь капитал удваиваются. В отчёте кэш схлопывается по счёту: берётся максимум из двух значений, а не сумма.

### У флоатеров будущие купоны не объявлены

`GetBondCoupons` знает даты, но для флоатеров `payOneBond` в будущих событиях равен `0`. Если сложить как есть, выпуск с полностью необъявленными купонами даст ровно `0,00 ₽/год` — в примере так выглядел `SU29029RMFS4`, а ещё по двум бумагам часть выплат была нулевой.

Инструмент подставляет последний известный купон для таких событий и выводит предупреждение с числом додуманных выплат, чтобы оценка не выглядела фактом.

### В операциях нет бумаги

`GetOperations` возвращает `operationType`, `payment`, `price`, `quantity`, `commission`, `accruedInt` — но не `ticker`, не `figi` и не `instrumentUid`. `description` в ответе тоже пустой.

Единственная зацепка — цена сделки. Проект сопоставляет её со средней ценой позиции (`averagePositionPrice`): точное совпадение — тикер, близкое (в пределах 2 ₽) — тикер с пометкой `~`, иначе — `цена 715.2`. Это эвристика, а не гарантия.

### Комиссии и НКД

- Комиссия приходит отдельными операциями `OPERATION_TYPE_BROKER_FEE`, а не полем в сделке; в блоке издержек они суммируются по модулю.
- НКД в сделке — `accruedInt`, в позиции — `currentNkd`. Это разные поля одного типа `MoneyValue`.
- Минимальная комиссия тарифа «Инвестор» — 15 ₽ за сделку: сделки меньше 5 000 ₽ дают эффективную ставку выше 0,3%, поэтому в отчёт попадает предупреждение о мелких покупках.

## Лимиты

Актуальная таблица — [developer.tbank.ru/invest/intro/intro/limits](https://developer.tbank.ru/invest/intro/intro/limits). Ключевое для этого проекта:

| Сервис | Лимит unary-запросов в минуту |
| --- | --- |
| Сервис инструментов | 200 |
| Сервис счетов | 100 |
| Сервис операций | 200 |

Суммарно с одного IP рекомендуется не превышать 50 запросов в секунду. Один отчёт — это 1 запрос счетов, 2–3 на счёт и по одному запросу на каждую уникальную облигацию и акцию/фонд, поэтому между запросами календаря стоит пауза 60 мс.

При превышении лимита приходит `429`; проект делает до трёх попыток с нарастающей паузой, а на `5xx` — короткий ретрай.

## CORS

API возвращает `Access-Control-Allow-Origin` с тем Origin, с которого пришёл запрос, и разрешает заголовки `authorization, content-type`:

```text
access-control-allow-origin: https://example.github.io
access-control-allow-headers: authorization,content-type
access-control-allow-methods: GET,POST,PUT,DELETE,OPTIONS
```

Поэтому страница работает и как локальный файл, и с GitHub Pages — прокси не нужен. Если браузер блокирует запрос, дело почти всегда в расширении, антивирусе с веб-экраном или VPN.

## Токены

- Токен создаётся в веб-кабинете: `tbank.ru/invest/settings` → «Токен для T-Invest API».
- Бывает read-only и полный. Для отчёта достаточно **read-only**.
- Время жизни задаётся при создании; отозванный токен перестаёт работать сразу, API отвечает `401`/`403`.
- В мобильном приложении раздела с токенами нет.

## Отладка

1. Откройте DevTools → Network, отфильтруйте `invest-public-api`.
2. `401/403` — токен отозван, скопирован не целиком или это токен другого контура (sandbox/production).
3. `429` — лимит; подождите минуту.
4. CORS-ошибка — проверьте, что страница открыта локально, и отключите блокировщики.
