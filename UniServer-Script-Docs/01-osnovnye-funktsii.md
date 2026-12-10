# Основные функции

Раздел объединяет базовые утилиты скриптового API, не привязанные к конкретной подсистеме сервера. В UniServer почти все обменные значения (поля сообщений, параметры страниц, документы журналов, ответы веб-обработчиков) проходят через `Variant`, поэтому скрипт постоянно приводит данные к строке, числу или проверяет «пустоту» перед записью в журнал или отправкой сообщения.


<a id="newpackedguid"></a>

# `NewPackedGuid` — Уникальный идентификатор (GUID)

## Синтаксис

```pascal
function NewPackedGuid: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает новую строку packed GUID.

> **Особенности:** Генерирует компактный идентификатор GUID в формате String UTF-8 (комбинация из 32-х символов без вспомогательных знаков). Внутри использует готовую библиотечную функцию `NewPackedGuid` из mORMot.


<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  Result_DocId := NewPackedGuid; // ScriptsCraneScale sme.Empty_OnExit
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`; `Материалы для документации/Скрипты/ScriptsBunkerScale`; `Материалы для документации/Скрипты/ScriptsCraneScale`

---

<a id="ispackedguid"></a>

# `IsPackedGuid` — Проверка packed GUID

## Синтаксис

```pascal
function IsPackedGuid(Guid: String): Boolean
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Guid` | `String` | проверяемая строка |

## Описание

Возвращает `True`, если строка имеет формат packed GUID, либо `False`, если не имеет.

> **Особенности:** Проверяет, что строка соответствует формату packed GUID. Внутри использует готовую библиотечную функцию `IsPackedGuid` из mORMot.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  if IsPackedGuid(NewDoc.Doc_Link) then
    AsyncExecProc(JournalName, 'UpdateSlaveDoc',
      _ObjEx(['MasterDoc', NewDoc, 'SaveRecord', True]));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`; `Материалы для документации/Скрипты/ScriptsJournal`

---

<a id="sleep"></a>

# `Sleep` — Приостановка потока

## Синтаксис

```pascal
procedure Sleep(Milliseconds: Integer)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Milliseconds` | `Integer` | Длительность паузы в миллисекундах |

## Описание

Приостанавливает выполнение скрипта на заданное число миллисекунд.

> **Особенности:** Значение задержки ограничивается диапазоном от 0 до 10000 мс. Передать можно любое число, но процедура автоматически приведёт его к границам этого диапазона.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  Sleep(500);                // пауза 500 мс
  DebugLog('готово');        // продолжение после паузы
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="isempty"></a>

# `IsEmpty` — Проверка пустого значения

## Синтаксис

```pascal
function IsEmpty(V: Variant): Boolean
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `V` | `Variant` | Проверяемое значение |

## Описание

Возвращает `True`, если значение считается пустым.

> **Особенности:** Для JSON-массива или объекта проверяется `Count = 0`. Для строк проверяется `Length = 0`; для остальных значений используется `VarIsEmptyOrNull`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  x: Variant;                // JSON-массив
begin
  x := _Arr();               // создать пустой массив
  if IsEmpty(x) then         // проверить пустоту
    DebugLog('пусто');       // ветка для пустого значения
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="varisemptyornull"></a>

# `VarIsEmptyOrNull` — Проверка Empty или Null

## Синтаксис

```pascal
function VarIsEmptyOrNull(V: Variant): Boolean
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `V` | `Variant` | Проверяемое значение |

## Описание

Возвращает `True`, если Variant пуст или равен `Null`.

> **Особенности:** Вызывает библиотечную `VarIsEmptyOrNull` для переданного Variant. Может некорректно работать со сложными объектами и JSON-строками. Является составной частью логики функции `IsEmpty`, поэтому не рекомендуется к самостоятельному использованию.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  v: Variant;                // Variant без присвоенного значения
begin
  if VarIsEmptyOrNull(v) then // проверка Empty/Null
    DebugLog('Empty или Null');
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="debuglog"></a>

# `DebugLog` — Вывод строки в лог-файл плагина

## Синтаксис

```pascal
procedure DebugLog(V: Variant)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `V` | `Variant` | Значение для вывода в лог-файл |

## Описание

Выводит значение в лог плагина для отладки сценария.

> **Особенности:** Записывает указанное значение в `EventScript.log`. Процедура сама преобразует `V` в строку, однако рекомендуется предварительно форматировать значение через `_ToStr()`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  x: String;                 // строка для вывода
begin
  x := '{"ID":10}';          // подготовить текст
  DebugLog(x);               // записать значение в лог-файл плагина
end
```

</details>

_Источники сведений:_ `Материалы для документации/functions.txt`; `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCoreScript.pas`

---
