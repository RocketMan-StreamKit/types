# Озвучення тексту (`tts`)

**Потрібно:** `TTS`

Відтворює синтезоване мовлення через налаштований користувачем TTS-движок (Piper, ElevenLabs або Windows SAPI). Враховує головний перемикач TTS, голосові налаштування та гучність з UI застосунку.

## Підключення

1. Додайте `"TTS"` до `permissions` у `manifest.json` (користувач підтверджує під час встановлення).
2. Перевіряйте під час виконання через `permissions.has(AddonsPermission.TTS)`.
3. Викликайте `tts.getEngine()`, щоб дізнатися, чи увімкнено озвучення і який движок активний.

```json
{
  "id": "my-addon",
  "permissions": ["TTS", "DASHBOARD_EVENTS"]
}
```

## Як це працює

- Використовує **ту саму** конфігурацію TTS, що й вбудовані налаштування «Text to speech» (движок, голоси, перемикач, гучність).
- Звук відтворюється в **головному вікні** (той самий шлях, що у внутрішнього `speakWithTTS`).
- **Мова:** передайте `options.language` (`en`, `ru`, `uk`) або опустіть — fastText визначає uk/ru/en автоматично (fallback на англійську).
- Для **повного** набору мов (~176 ISO-кодів) окремо використовуйте [`language.detect`](./api-language.md) (дозвіл TTS не потрібен). Сам TTS як і раніше використовує лише `en` / `ru` / `uk`.
- **Гучність:** `options.volumeMultiplier` масштабує відтворення відносно гучності TTS користувача (`0` = тиша, `1` = повна гучність користувача). Значення вище `1` обмежуються до `1` — аддон не може зробити озвучення гучнішим за налаштування користувача.
- **Черга:** TTS-менеджер основного процесу серіалізує паралельні виклики синтезу `speak` / `prepare` (від аддонів і від застосунку). `playPrepared` лише відтворює вже синтезований кліп.

## `tts.getEngine()`

Повертає активний движок і чи увімкнено озвучення в налаштуваннях.

```js
const { success, engine, enabled, message } = await tts.getEngine();
// success: boolean
// engine: 'piper' | 'elevenlabs' | 'windows'  (коли success)
// enabled: boolean                             (коли success)
// message: string                              (коли !success)
```

| Поле | Опис |
| --- | --- |
| `engine` | Активний движок синтезу з налаштувань користувача |
| `enabled` | `false`, якщо користувач вимкнув TTS глобально — `speak` поверне `{ success: false }` |

Коли озвучує StreamKit+ AI (за замовчуванням), `engine` дорівнює `'elevenlabs'`.

## `tts.getVoiceInfo(language?)`

Повертає **зведення активного голосу** для налаштованого движка, щоб аддони могли підлаштовувати LLM-промпти (стать / характер озвучення) під голос, обраний стрімером.

```js
const {
  success,
  engine,
  enabled,
  voiceName,
  voiceId,
  gender,
  language,
  message,
} = await tts.getVoiceInfo('uk');
```

| Поле | Опис |
| --- | --- |
| `engine` / `enabled` | Те саме значення, що в `getEngine()` |
| `voiceName` | Людинозрозуміла назва голосу / моделі, якщо відома (`null`, якщо не задано) |
| `voiceId` | Id голосу ElevenLabs або ключ моделі Piper; інакше `null` |
| `gender` | `male` / `female` / `neutral`, якщо движок віддає стать; інакше `null` (можна вивести з `voiceName`) |
| `language` | Мовний ключ для вибору голосу Piper / Windows; `null` для ElevenLabs (спільний голос) |

Необов'язковий `language` (`en` / `ru` / `uk`) вказує, який голос Piper / Windows описувати; якщо пропущено, хост бере мову UI застосунку (з запасним варіантом — перший налаштований голос).

## `tts.listVoices(language?)`

Повертає голоси, які можна передати як `voiceId` у `tts.speak` і `tts.prepare`. Спочатку йдуть голоси мови `language` (`en` / `ru` / `uk`, за замовчуванням мова застосунку); решта зі списку не прибирається.

Список залежить від того, що озвучує зараз:

| Джерело | Голоси |
| --- | --- |
| StreamKit+ AI | Голоси каталогу |
| Власний ElevenLabs | Голоси акаунта користувача |
| Piper | Завантажені користувачем моделі, `id` — ключ моделі |
| Windows | Встановлені голоси `en` / `ru` / `uk`, `id` — ім'я голосу |

Голос Piper або Windows говорить лише своєю мовою: якщо текст іншою мовою, звучить голос користувача для цієї мови. Якщо мова тексту відома, передавайте `options.language`. Перше повідомлення новим голосом Piper озвучується довше, бо завантажується модель.

```js
const { success, selectable, voices, message } = await tts.listVoices('uk');

const voice = voices?.find(item => item.gender === 'female');
await tts.speak('Дякую за донат!', {
  language: 'uk',
  voiceId: voice?.id,
});
```

| Поле | Опис |
| --- | --- |
| `selectable` | `true`, якщо `voiceId` враховується. `false`, якщо користувач вимкнув «Дозволити аддонам обирати голос»; `voices` тоді порожній |
| `voices[].id` | Значення для `voiceId` |
| `voices[].name` | Ім'я голосу |
| `voices[].gender` | `male` / `female` / `neutral` або `null`, якщо невідома |
| `voices[].language` | Основна мова голосу (дволітерний код) або `null`, якщо невідома |
| `voices[].multiplier` | Множник ціни: `2` витрачає вдвічі більше AI-кредитів користувача, ніж `1`. Для власних рушіїв користувача завжди `1` |
| `voices[].previewUrl` | Посилання на готовий приклад (прослуховування не витрачає кредити) або `null` |

`success: false` з `message` означає, що список голосів не вдалося завантажити (немає ліцензії, ключа ElevenLabs або зв'язку).

Неправильний або видалений `voiceId` не спричиняє помилку: звучить голос користувача. Id можна зберігати в налаштуваннях аддона й передавати без перевірки. Дорогі голоси (`multiplier` більше `1`) нехай обирає сам користувач.

## `tts.speak(text, options?)`

| Параметр | Обов'язковий | Опис |
| --- | --- | --- |
| `text` | так | Текст для озвучення (обрізається; порожній текст — помилка) |
| `options.language` | ні | `en`, `ru` або `uk`. Якщо не вказано — мова визначається автоматично |
| `options.volumeMultiplier` | ні | `0`…`1` відносно гучності TTS користувача. Значення вище `1` обмежуються до `1` |
| `options.voiceId` | ні | Id голосу з `tts.listVoices`. Якщо не вказано або він недоступний, звучить голос користувача |

```js
await tts.speak('Дякую за фоллоу!');

await tts.speak('Дякую за донат!', { language: 'uk' });

await tts.speak('Тихе сповіщення', { volumeMultiplier: 0.5 });
```

Повертає `{ success: boolean, message?: string }`.

Типові значення `message` при `success: false`:

| Повідомлення | Причина |
| --- | --- |
| `TTS is disabled` | Користувач вимкнув TTS у налаштуваннях |
| `Text is empty` | Порожній або з пробілів `text` |
| `No TTS model configured for this language` | Движок Piper, немає моделі для визначеної мови |
| `Permission TTS is required…` | Немає дозволу в маніфесті (перевірка в пісочниці) |
| `Prepared TTS clip not found or expired` | `playPrepared` / `discardPrepared` з невідомим або простроченим id |
| Помилки ElevenLabs / Windows | Квота API, голос не обрано, платформа недоступна тощо |

## `tts.prepare(text, options?)` / `tts.playPrepared(id, options?)` / `tts.discardPrepared(id)`

Синтез **заздалегідь**, щоб затримка / LLM могли йти паралельно з API / Piper. Кліпи живуть у main-процесі **10 хвилин**, потім закінчуються.

| Метод | Опис |
| --- | --- |
| `prepare(text, options?)` | Лише синтез → `{ success, id?, message? }`. `options.language` і `options.voiceId` як у `speak` |
| `playPrepared(id, options?)` | Один раз відтворити і спожити `id`. Опційний `volumeMultiplier` як у `speak` |
| `discardPrepared(id)` | Видалити без відтворення |

```js
const delayMs = 5000;
const delayDone = new Promise(resolve => setTimeout(resolve, delayMs));

const reply = 'Дякую за донат!';
const prepared = await tts.prepare(reply, { language: 'uk' });

await delayDone;

if (prepared.success && prepared.id) {
  await tts.playPrepared(prepared.id);
} else {
  await tts.speak(reply, { language: 'uk' });
}
```

**Черга:** `prepare` і `speak` ділять одну чергу синтезу. `playPrepared` лише запускає playback.

## Приклад: озвучення при події дашборду

```js
if (!permissions.has(AddonsPermission.TTS)) {
  console.warn('TTS не надано');
  return;
}

events.On('onDonation', async payload => {
  const { success, enabled } = await tts.getEngine();
  if (!success || !enabled) {
    return;
  }

  const username = payload.body?.username || 'глядач';
  await tts.speak(`Дякую ${username} за донат!`, {
    volumeMultiplier: 0.8,
  });
});
```

Див. також [Дозволи](./permissions.md) та [Огляд API](./api-overview.md).
