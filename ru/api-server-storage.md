# Хранилище на сервере (`serverStorage`)

Key-value хранилище JSON-данных аддона на сервере StreamKit+, внутри заказа лицензии пользователя. Эти данные могут читать другие продукты RocketMan — например, аддон Twitch сохраняет информацию о клипах, а StreamAlerts её показывает.

- **Разрешение не нужно.**
- Нужна **активная лицензия**; `remove()` и `clear()` работают и без неё.
- Аддон должен быть **опубликован в каталоге** (его `id` из манифеста), иначе вызовы вернут `addon_not_found`.
- **Лимит:** 5 МБ на аддон, считается по несжатому JSON (сумма `key` + `JSON.stringify(value)` по всем ключам). Значение в байтах — `serverStorage.limit`.
- **Ключи:** `[A-Za-z0-9_.:-]`, 1–128 символов. До 500 ключей за один `getMany` / `batch` / `remove`.
- Каждый аддон видит только свои ключи.

Запросы выполняет основной процесс и сам добавляет авторизацию лицензии: ключ лицензии аддону не передаётся.

## Результаты

Методы не выбрасывают исключений. Они возвращают `{ success: true, … }` или `{ success: false, error, … }`.

| `error` | Значение |
| --- | --- |
| `license_invalid` | Нет активной лицензии |
| `addon_not_found` | Аддона нет в каталоге |
| `invalid_key` | Неверный ключ (указан в поле `key`) |
| `invalid_value` | Значение нельзя сериализовать в JSON (`undefined`, функция, цикл) |
| `invalid_payload` | Неверные аргументы или запрос больше 24 МБ |
| `batch_too_large` | Больше `max` (500) ключей за вызов |
| `quota_exceeded` | Изменение превысит лимит (`bytes`, `limit`); данные не изменены |
| `unsupported` | На сервере ещё нет эндпоинтов хранилища |
| `network_error` / `request_failed` | Сервер недоступен / другая ошибка |

Результаты записи (`set`, `batch`, `remove`) содержат занятое место: `{ written, removed, bytes, limit, diskBytes, keys, updated }`.

## Методы

| Метод | Результат |
| --- | --- |
| `set(key, value)` | Записать значение |
| `get(key)` | `{ key, exists, value, updated }`; `value` — `null`, если ключа нет |
| `getMany(keys?)` | `{ values: { [key]: { value, updated } } }`; без `keys` — все ключи |
| `batch({ set?, remove? })` | Атомарная запись + удаление (всё или ничего; сначала удаление) |
| `remove(key \| keys)` | Удалить ключи |
| `clear()` | Удалить все ключи → `{ deleted }` |
| `list()` | Ключи без значений + занятое место: `{ bytes, limit, diskBytes, keys, updated, list: [{ key, bytes, updated }] }` |

```js
const saved = await serverStorage.set('clips', [{ id: 'c1', title: 'GG' }]);
if (!saved.success) {
  if (saved.error === 'quota_exceeded') {
    console.warn('Хранилище заполнено', saved.bytes, saved.limit);
  }
} else {
  console.log(`Занято ${saved.bytes} из ${saved.limit} байт`);
}

const res = await serverStorage.get('clips');
if (res.success && res.exists) {
  console.log(res.value);
}

await serverStorage.batch({
  set: { 'clip:c2': { title: 'Nice' } },
  remove: ['clip:c1'],
});
```

Пользователь видит, сколько места занимает каждый аддон, в **Настройки → Основные → Данные на сервере** и может удалить данные там.
