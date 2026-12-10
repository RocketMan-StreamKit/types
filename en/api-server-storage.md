# Server storage (`serverStorage`)

Key-value JSON storage of your addon on the StreamKit+ server, inside the user's license order. Other RocketMan products can read this data — for example, a Twitch addon saves clip info and StreamAlerts shows it.

- **No permission** is required.
- Needs an **active license**; `remove()` and `clear()` work without one.
- The addon must be **published in the catalog** (its manifest `id`), otherwise calls fail with `addon_not_found`.
- **Limit:** 5 MB per addon, counted as uncompressed JSON (sum of `key` + `JSON.stringify(value)` over all keys). `serverStorage.limit` holds the value in bytes.
- **Keys:** `[A-Za-z0-9_.:-]`, 1–128 characters. Up to 500 keys per `getMany` / `batch` / `remove`.
- Each addon sees only its own keys.

Requests are sent by the main process, which adds the license auth: the addon never receives the license key.

## Results

Methods never throw. They resolve to `{ success: true, … }` or `{ success: false, error, … }`.

| `error` | Meaning |
| --- | --- |
| `license_invalid` | No active license |
| `addon_not_found` | Addon id is not in the catalog |
| `invalid_key` | Bad key (`key` field names it) |
| `invalid_value` | Value is not JSON-serializable (`undefined`, function, cycle) |
| `invalid_payload` | Bad arguments or request larger than 24 MB |
| `batch_too_large` | More than `max` (500) keys in one call |
| `quota_exceeded` | Change would exceed the limit (`bytes`, `limit`); nothing was changed |
| `unsupported` | Server has no storage endpoints yet |
| `network_error` / `request_failed` | Server not reachable / other error |

Write results (`set`, `batch`, `remove`) include the used space: `{ written, removed, bytes, limit, diskBytes, keys, updated }`.

## Methods

| Method | Returns |
| --- | --- |
| `set(key, value)` | Write one value |
| `get(key)` | `{ key, exists, value, updated }`; `value` is `null` when missing |
| `getMany(keys?)` | `{ values: { [key]: { value, updated } } }`; omit `keys` to read all |
| `batch({ set?, remove? })` | Atomic write + remove (all or nothing; removal first) |
| `remove(key \| keys)` | Remove keys |
| `clear()` | Remove every key → `{ deleted }` |
| `list()` | Keys without values + used space: `{ bytes, limit, diskBytes, keys, updated, list: [{ key, bytes, updated }] }` |

```js
const saved = await serverStorage.set('clips', [{ id: 'c1', title: 'GG' }]);
if (!saved.success) {
  if (saved.error === 'quota_exceeded') {
    console.warn('Server storage is full', saved.bytes, saved.limit);
  }
} else {
  console.log(`Used ${saved.bytes} of ${saved.limit} bytes`);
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

The user sees the space each addon uses in **Settings → Main → Data on the server** and can delete it there.
