# JSON-объекты

JSON — основной формат данных в скриптах UniServer.
Сообщения несут `Value` типа `Variant`, часто как JSON-объект;
фильтры `GetRecords`, документы `SetRecord`, параметры `ReturnPage` и ответы страниц данных собираются через `_Obj` / `_Arr` / `_Json`.
Функции `_ArrEx` / `_ObjEx` создают объект сразу со значениями;
`_Copy` копирует JSON через строковое представление.
`QuotedStrJSON` и `EscapeJSON` готовят безопасные фрагменты для ручной сборки JSON-текста.
Правило платформы: сначала объект (`_Json` / `_Obj` / `_Arr`), затем поля; обратно в текст — обычно `_ToStr`.

## JSON-объект и JSON-массив

После `_Obj` / `_Arr` / `_Json` / `_ObjEx` / `_ArrEx` переменная хранит JSON-объект (`IScriptJsonVar`).
Поля объекта часто читают и пишут по имени (`x.ID`, `x.Enabled := True`);
для перебора, проверки и изменения коллекции используют члены ниже.

| Член | Сигнатура | Назначение |
|------|-----------|------------|
| `_Kind` | `property _Kind: TDocVariantKind` | тип: `dvUndefined`, `dvObject` или `dvArray` |
| `_Count` | `property _Count: Integer` | число элементов |
| `Name` | `function Name(Idx: Integer): String` | имя поля объекта по индексу |
| `Value` | `function Value(Idx: Variant): Variant` | значение по индексу (массив или объект) или имени (объект); также присвоение значения `Value('Field') := 42` |
| `Exists` | `function Exists(Name: String): Boolean` | есть ли имя в объекте (или значение в массиве) |
| `Add` | `function Add(V: Variant): Integer` | добавить элемент в массив, вернуть индекс |
| `AddValue` | `function AddValue(Name: String; V: Variant): Integer` | добавить поле в объект, вернуть индекс |
| `Delete` | `procedure Delete(Idx: Integer)` | удалить элемент по индексу |
| `UpdateObject` | `procedure UpdateObject(Value: Variant)` | установить значения полей объекта в значения из переданного объекта `Value` |
| `ToString` | `function ToString: String` | перевести структуру в строку (в скриптах чаще используют `_ToStr`) |

```pascal
x := _Obj();
x.AddValue('ID', 10);
if x.Exists('ID') then
  DebugLog(x.Name(0) + '=' + _ToStr(x.Value(0)));

Docs := GetRecords('WeighingJournal', Args);
Doc := Docs.Value(0);  // элемент JSON-массива
```

_Источник:_ `EventScript_desc.odt`; `fsJsonVar.pas`; примеры — Scripts* (`Exists`, `Value`, `Name`, `AddValue`).


<a id="quotedstrjson"></a>

# `QuotedStrJSON` — Строка в кавычках JSON

## Синтаксис

```pascal
function QuotedStrJSON(S: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `S` | `String` | Строка |

## Описание

Возвращает строку в JSON-кавычках.

> **Особенности:** Заключает строку в JSON-кавычки.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(QuotedStrJSON('a"b')); // строка в JSON-кавычках с экранированием:
                                  // "a\"b"
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="escapejson"></a>

# `EscapeJSON` — Экранирование JSON

## Синтаксис

```pascal
function EscapeJSON(S: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `S` | `String` | Строка |

## Описание

Возвращает строку с экранированными спецсимволами JSON.

> **Особенности:** Экранирует спецсимволы для JSON-строки.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(EscapeJSON('a"b')); // экранирование спецсимволов JSON без внешних кавычек:
                               // a\"b
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="arr"></a>

# `_Arr` — Создание JSON-массива

## Синтаксис

```pascal
function _Arr: Variant
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает новый пустой JSON-массив.

> **Особенности:** Создаёт переменную для хранения JSON-массива.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  x: Variant;                // JSON-массив
begin
  x := _Arr();               // создать пустой JSON-массив
  x.Add(10);                 // добавить элемент
  DebugLog(_ToStr(x));       // вывести массив как строку
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCommon.pas`

---

<a id="arrex"></a>

# `_ArrEx` — Создание JSON-массива со значениями

## Синтаксис

```pascal
function _ArrEx(A: array of Variant): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `A` | `array of Variant` | массив начальных значений для JSON-массива (по EventScript_desc.odt) |

## Описание

Возвращает JSON-массив, сразу заполненный переданными значениями.

> **Особенности:** Создаёт JSON-массив и добавляет переданные значения.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  x: Variant;
begin
  x := _ArrEx([1, 2, 3]);     // создать массив с начальными значениями
  DebugLog(_ToStr(x));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCommon.pas`

---

<a id="obj"></a>

# `_Obj` — Создание JSON-объекта

## Синтаксис

```pascal
function _Obj: Variant
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает новый пустой JSON-объект.

> **Особенности:** Создаёт переменную для хранения JSON-объекта.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  x: Variant;
begin
  x := _Obj();               // создать пустой JSON-объект
  x.AddValue('ID', 10);      // добавить поле
  DebugLog(_ToStr(x));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCommon.pas`

---

<a id="objex"></a>

# `_ObjEx` — Создание JSON-объекта со значениями

## Синтаксис

```pascal
function _ObjEx(A: array of Variant): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `A` | `array of Variant` | пары имя–значение для JSON-объекта |

## Описание

Возвращает JSON-объект из переданных пар имя—значение.

> **Особенности:** Создаёт JSON-объект из переданных пар имя—значение.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  x: Variant;
begin
  x := _ObjEx(['ID', 10, 'Name', 'X']); // объект из пар имя/значение
  DebugLog(_ToStr(x));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCommon.pas`

---

<a id="json"></a>

# `_Json` — Создание JSON-объекта или массива из строки

## Синтаксис

```pascal
function _Json(S: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `S` | `String` | строка описания объекта или массива JSON |

## Описание

Возвращает JSON-объект или JSON-массив, разобранный из строки.

> **Особенности:** Создаёт JSON-объект или JSON-массив из строки.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  x: Variant;
begin
  x := _Json('{"ID":10}');   // разобрать JSON-строку
  DebugLog(_ToStr(x));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCommon.pas`

---

<a id="copy"></a>

# `_Copy` — Копирование значения

## Синтаксис

```pascal
function _Copy(V: Variant): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `V` | `Variant` | Значение |

## Описание

Возвращает копию значения.

> **Особенности:** JSON-объект или JSON-массив копируется через его строковое представление; прочие значения возвращаются без такого копирования.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  a, b: Variant;
begin
  a := _Json('{"ID":10}');   // исходный объект
  b := _Copy(a);             // копия JSON-значения
  a.ID := 42;                // изменяем объект a
  DebugLog(_ToStr(b));       // в лог выведет скопированное значение:
                             // {"ID":10}
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="tostr"></a>

# `_ToStr` — Преобразование значения в строку

## Синтаксис

```pascal
function _ToStr(V: Variant; Format: Boolean = False): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `V` | `Variant` | JSON-объект / JSON-массив или иное значение для преобразования в строку |
| `Format` | `Boolean` | выполнять ли форматирование (переводы строк, отступы) текста JSON при переводе в строку |

## Описание

Возвращает преобразованное значение `V: Variant` в `String`.

> **Особенности:** Для JSON-объекта или JSON-массива возвращает его текстовое представление. При `Format = True` применяет `JsonReformat`. Для даты формирует ISO 8601 с разделителем `T` и миллисекундами.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  x: Variant;                // JSON-объект
  s: String;                 // строковый результат
begin
  x := _Json('{"ID":10}');   // разобрать JSON-строку в объект
  s := _ToStr(x);            // преобразовать объект в строку
  DebugLog(s);               // записать результат в лог:
                             // {"ID":10}
  s := _ToStr(x, True);      // то же с форматированием JSON
  DebugLog(s);               // записать результат в лог:
                             // {
                             //     "ID": 10
                             // }
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCommon.pas`

---
