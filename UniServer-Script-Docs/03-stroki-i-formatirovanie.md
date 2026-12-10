# Строки и форматирование

Строковый слой API закрывает повседневную обработку текста:
регистр, длина, поиск, замена и форматирование.
Поиск `Pos` и замена `StringReplace` выполняются без учёта регистра — это нужно учитывать при сравнении кодов,
номеров ТС и имён полей.
Семейство `Format` / `FormatUtf8` / `FormatJson` / `FormatFloat` собирает строки для логов, HTTP-ответов и JSON.
Строковые функции не «знают» о сервере — они готовят данные, которые затем уходят в `ReturnText`, сообщение или поле журнала.

<a id="quotedstr"></a>

# `QuotedStr` — Заключение строки в кавычки

## Синтаксис

```pascal
function QuotedStr(S: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `S` | `String` | Строка |

## Описание

Возвращает строку в кавычках Pascal (или SQL).

> **Особенности:** Возвращает строку в кавычках Pascal (или SQL).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  s: String;                 // результат с кавычками
begin
  s := QuotedStr('abc');     // обернуть строку в кавычки
  DebugLog(s);               // вывести результат
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="uppercase"></a>

# `UpperCase` — Верхний регистр

## Синтаксис

```pascal
function UpperCase(S: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `S` | `String` | Строка |

## Описание

Возвращает копию строки в верхнем регистре.

> **Особенности:** Переводит строку в верхний регистр.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(UpperCase('abc')); // преобразовать к верхнему регистру:
                              // ABC
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="lowercase"></a>

# `LowerCase` — Нижний регистр

## Синтаксис

```pascal
function LowerCase(S: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `S` | `String` | Строка |

## Описание

Возвращает копию строки в нижнем регистре.

> **Особенности:** Переводит строку в нижний регистр.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(LowerCase('ABC')); // преобразовать к нижнему регистру:
                              // abc
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="length"></a>

# `Length` — Длина строки

## Синтаксис

```pascal
function Length(S: String): Integer
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `S` | `String` | Строка |

## Описание

Возвращает длину строки в символах.

> **Особенности:** Возвращает число символов в строке.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(Length('abc')); // длина строки:
                           // 3
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="pos"></a>

# `Pos` — Поиск подстроки

## Синтаксис

```pascal
function Pos(SubStr: String; Str: String): Integer
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `SubStr` | `String` | Подстрока для поиска |
| `Str` | `String` | Строка, в которой ищем |

## Описание

Возвращает позицию вхождения подстроки или 0, если подстрока не найдена.

> **Особенности:** Используется регистронезависимый поиск `PosI` из RTL.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(Pos('b', 'abc')); // позиция подстроки (поиск без учёта регистра):
                             // 2
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="stringreplace"></a>

# `StringReplace` — Замена подстрок

## Синтаксис

```pascal
function StringReplace(const S, OldPattern, NewPattern: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `S` | `String` | Исходная строка |
| `OldPattern` | `String` | Подстрока для поиска |
| `NewPattern` | `String` | Подстрока для замены |

## Описание

Возвращает строку после замены вхождений подстроки.

> **Особенности:** Используются флаги `rfReplaceAll` и `rfIgnoreCase` в `StringReplace` из RTL.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(StringReplace('a-a', 'a', 'x')); // заменить все вхождения без учёта регистра:
                                            // x-x
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="format"></a>

# `Format` — Форматирование строки

## Синтаксис

```pascal
function Format(Fmt: String; Args: array of Variant): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Fmt` | `String` | Шаблон форматирования |
| `Args` | `array of Variant` | Аргументы |

## Описание

Возвращает строку, собранную по шаблону из аргументов.

> **Особенности:** Собирает строку по шаблону и аргументам.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(Format('%s-%d', ['A', 1])); // сформировать строку по шаблону Format
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="formatutf8"></a>

# `FormatUtf8` — Форматирование UTF-8

## Синтаксис

```pascal
function FormatUtf8(Fmt: String; Args: array of Variant): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Fmt` | `String` | Шаблон форматирования |
| `Args` | `array of Variant` | Аргументы |

## Описание

Возвращает строку, собранную по шаблону из аргументов.

> **Особенности:** Собирает строку по шаблону и аргументам. В шаблоне используются символ `%` для подстановки аргументов.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(FormatUtf8('% %', ['тест', 42])); // форматирование через FormatUtf8
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="formatjson"></a>

# `FormatJson` — Форматирование для JSON

## Синтаксис

```pascal
function FormatJson(Fmt: String; Args: array of Variant): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Fmt` | `String` | Шаблон форматирования |
| `Args` | `array of Variant` | Аргументы |

## Описание

Возвращает строку, подготовленную для JSON-контекста.

> **Особенности:** Форматирует строку для использования в JSON-контексте. В шаблоне используются символ `?` для подстановки аргументов.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(FormatJson('{"n":?,"v":?}', ['x', 42])); // форматирование с JSON-экранированием аргументов:
                                                    // {"n":"x","v":42}
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="formatfloat"></a>

# `FormatFloat` — Форматирование вещественного числа

## Синтаксис

```pascal
function FormatFloat(Fmt: String; Value: Double): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Fmt` | `String` | Шаблон форматирования |
| `Value` | `Double` | Значение |

## Описание

Возвращает текстовое представление вещественного числа по шаблону.

> **Особенности:** Форматирует `Double` по заданному шаблону.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(FormatFloat('0.00', 1.5)); // формат вещественного числа
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---
