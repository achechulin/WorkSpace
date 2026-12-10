# Сервер. Отправка сообщений

Сообщения — шина взаимодействия плагинов и ядра UniServer.
Имя сообщения имеет вид `ИмяПлагина.ИмяСообщения`;
в Scripts* команду почти всегда собирают как `PluginName + '.Command'`.
У сообщения есть `Value` (`Variant`), опциональный `Blob`, метка времени и признак устаревания.
`NewMessage` / `NewMessageEx` создают объект с данными сообщения;
`PostMsg` ставит в очередь асинхронно;
`SendMsg` ждёт обработки до `Timeout` мс и возвращает поле `Result`.
В Конструкторе в cmd-скриптах ответ кладут в `Msg.Result`.
Через эту же шину уходят операции Универсальных журналов.

<a id="newmessage"></a>

# `NewMessage` — Создание сообщения

## Синтаксис

```pascal
function NewMessage(MsgName: String; Value: Variant): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `MsgName` | `String` | Имя сообщения вида `ИмяПлагина.ИмяСообщения` |
| `Value` | `Variant` | Данные сообщения |

## Описание

Возвращает новый объект сообщения с именем и данными `Value`.

> **Особенности:** Имя сообщения имеет вид `ИмяПлагина.ИмяСообщения`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  LMsg: Variant; // объект сообщения
begin
  LMsg := NewMessage('Camera1.GetFrameJpg', ''); // создать сообщение по имени
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="newmessageex"></a>

# `NewMessageEx` — Создание расширенного сообщения

## Синтаксис

```pascal
function NewMessageEx(MsgName: String; Value: Variant; Blob, CurrentUser: Variant; Timeout: Integer): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `MsgName` | `String` | Имя сообщения вида `ИмяПлагина.ИмяСообщения` |
| `Value` | `Variant` | Данные сообщения (`Variant`) |
| `Blob` | `Variant` | Двоичные данные сообщения (`IBlob`) |
| `CurrentUser` | `Variant` | Пользователь, от имени которого создаётся сообщение (`IUser`) |
| `Timeout` | `Integer` | Таймаут доставки сообщения в миллисекундах |

## Описание

Возвращает новый объект сообщения с `Value`, `Blob`, пользователем и таймаутом.

> **Особенности:** Имя сообщения имеет вид `ИмяПлагина.ИмяСообщения`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  LMsg: Variant;
begin
  // Blob/User/Timeout
  LMsg := NewMessageEx('Camera1.GetFrameJpg', '', Null, Null, 0);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="postmsg"></a>

# `PostMsg` — Асинхронная отправка сообщения

## Синтаксис

```pascal
procedure PostMsg(Msg: Variant);
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Msg` | `Variant` | Объект сообщения для асинхронной постановки в очередь |

## Описание

Ставит сообщение в очередь асинхронно без ожидания ответа.

> **Особенности:** Асинхронная постановка в очередь; в Scripts* — FixPhoto, SaveRecord, Enable (fire-and-forget). Глобальная `PostMsg` не возвращает значение (в отличие от `TICoreMessages.PostMsg`).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  PostMsg(NewMessage(PluginName + '.FixPhoto', '')); // fire-and-forget
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/Скрипты/ScriptsAutoControl`

---

<a id="sendmsg"></a>

# `SendMsg` — Синхронная отправка сообщения

## Синтаксис

```pascal
function SendMsg(Msg: Variant; Timeout: Integer): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Msg` | `Variant` | Объект сообщения для синхронной отправки |
| `Timeout` | `Integer` | Таймаут ожидания обработки сообщения, в миллисекундах; `-1` — бесконечное ожидание |

## Описание

Возвращает поле `Result` сообщения после синхронной обработки подписчиками.

> **Особенности:** Ожидает обработку до `Timeout` мс; `-1` означает бесконечное ожидание. Результат берётся из поля `Result` сообщения. Синхронная отправка; результат — поле `Result` сообщения после ожидания. В Конструкторе в cmd-скриптах ответ кладут в `Msg.Result`; снаружи читают значение `SendMsg(...)`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  LMsg, LRes: Variant;
begin
  // ScriptsAutoControl: имя = PluginName + '.Command'
  LMsg := NewMessage(PluginName + '.FindPassDoc', _ToStr(_ObjEx(['Method', 'RFID', 'Label', RFID])));
  LRes := SendMsg(LMsg, 2000);
  DebugLog(_ToStr(LRes));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/Скрипты/ScriptsAutoControl`

---
