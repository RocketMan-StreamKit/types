# Сховище на сервері (`serverStorage`)

Key-value сховище JSON-даних аддона на сервері StreamKit+, всередині замовлення ліцензії користувача. Ці дані можуть читати інші продукти RocketMan — наприклад, аддон Twitch зберігає інформацію про кліпи, а StreamAlerts її показує.

- **Дозвіл не потрібен.**
- Потрібна **активна ліцензія**; `remove()` і `clear()` працюють і без неї.
- Аддон має бути **опублікований у каталозі** (його `id` з маніфесту), інакше виклики повернуть `addon_not_found`.
- **Ліміт:** 5 МБ на аддон, рахується за нестиснутим JSON (сума `key` + `JSON.stringify(value)` по всіх ключах). Значення в байтах — `serverStorage.limit`.
- **Ключі:** `[A-Za-z0-9_.:-]`, 1–128 символів. До 500 ключів за один `getMany` / `batch` / `remove`.
- Кожен аддон бачить лише свої ключі.

Запити виконує основний процес і сам додає авторизацію ліцензії: ключ ліцензії аддону не передається.

## Результати

Методи не викидають винятків. Вони повертають `{ success: true, … }` або `{ success: false, error, … }`.

| `error` | Значення |
| --- | --- |
| `license_invalid` | Немає активної ліцензії |
| `addon_not_found` | Аддона немає в каталозі |
| `invalid_key` | Невірний ключ (вказаний у полі `key`) |
| `invalid_value` | Значення не можна серіалізувати в JSON (`undefined`, функція, цикл) |
| `invalid_payload` | Невірні аргументи або запит більший за 24 МБ |
| `batch_too_large` | Більше `max` (500) ключів за виклик |
| `quota_exceeded` | Зміна перевищить ліміт (`bytes`, `limit`); дані не змінено |
| `unsupported` | На сервері ще немає ендпоінтів сховища |
| `network_error` / `request_failed` | Сервер недоступний / інша помилка |

Результати запису (`set`, `batch`, `remove`) містять зайняте місце: `{ written, removed, bytes, limit, diskBytes, keys, updated }`.

## Методи

| Метод | Результат |
| --- | --- |
| `set(key, value)` | Записати значення |
| `get(key)` | `{ key, exists, value, updated }`; `value` — `null`, якщо ключа немає |
| `getMany(keys?)` | `{ values: { [key]: { value, updated } } }`; без `keys` — усі ключі |
| `batch({ set?, remove? })` | Атомарний запис + видалення (все або нічого; спочатку видалення) |
| `remove(key \| keys)` | Видалити ключі |
| `clear()` | Видалити всі ключі → `{ deleted }` |
| `list()` | Ключі без значень + зайняте місце: `{ bytes, limit, diskBytes, keys, updated, list: [{ key, bytes, updated }] }` |

```js
const saved = await serverStorage.set('clips', [{ id: 'c1', title: 'GG' }]);
if (!saved.success) {
  if (saved.error === 'quota_exceeded') {
    console.warn('Сховище заповнене', saved.bytes, saved.limit);
  }
} else {
  console.log(`Зайнято ${saved.bytes} з ${saved.limit} байт`);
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

Користувач бачить, скільки місця займає кожен аддон, у **Налаштування → Основні → Дані на сервері** і може видалити дані там.
