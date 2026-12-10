# Представление HEX чисел

HEX-преобразования обслуживают обмен с оборудованием и двоичными протоколами:
вес, пакеты весов, кадры устройств часто приходят или уходят как HEX-строки фиксированной ширины
(`ByteToHex`, `WordToHex`, `IntToHex` и обратные `HexTo*`).
`StrToHex` / `HexToStr` учитывают кодовую страницу через `TSynAnsiConvert`.
Раздел тесно связан с CRC: контрольные суммы считаются по HEX-представлению буфера.

<a id="bytetohex"></a>

# `ByteToHex` — Byte в HEX

## Синтаксис

```pascal
function ByteToHex(Value: Byte): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `Byte` | Значение |

## Описание

Возвращает HEX-строку для значения `Byte`.

> **Особенности:** Возвращает HEX-строку фиксированной ширины 2 символа.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(ByteToHex(255)); // Byte -> HEX (ширина 2)
                            // FF
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="wordtohex"></a>

# `WordToHex` — Word в HEX

## Синтаксис

```pascal
function WordToHex(Value: Word): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `Word` | Значение |

## Описание

Возвращает HEX-строку для значения `Word`.

> **Особенности:** Возвращает HEX-строку фиксированной ширины 4 символа.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(WordToHex(65535)); // Word -> HEX (ширина 4)
                              // FFFF
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="inttohex"></a>

# `IntToHex` — Integer в HEX

## Синтаксис

```pascal
function IntToHex(Value: Integer): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `Integer` | Значение |

## Описание

Возвращает HEX-строку для значения `Integer`.

> **Особенности:** Возвращает HEX-строку фиксированной ширины 8 символов.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(IntToHex(1)); // Integer -> HEX (ширина 8)
                         // 00000001
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="int64tohex"></a>

# `Int64ToHex` — Int64 в HEX

## Синтаксис

```pascal
function Int64ToHex(Value: Int64): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `Int64` | Значение |

## Описание

Возвращает HEX-строку для значения `Int64`.

> **Особенности:** Возвращает HEX-строку фиксированной ширины 16 символов.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(Int64ToHex(1)); // Int64 -> HEX (ширина 16)
                           // 0000000000000001
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="doubletohex"></a>

# `DoubleToHex` — Double в HEX

## Синтаксис

```pascal
function DoubleToHex(Value: Double): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `Double` | Значение |

## Описание

Возвращает HEX-представление значения `Double`.

> **Особенности:** Преобразует `Double` в HEX-строку фиксированной ширины в 16 символов.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(DoubleToHex(1.0)); // Double -> HEX
                              // 000000000000F03F
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="singletohex"></a>

# `SingleToHex` — Single в HEX

## Синтаксис

```pascal
function SingleToHex(Value: Single): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `Single` | Значение |

## Описание

Возвращает HEX-представление значения `Single`.

> **Особенности:** Преобразует `Single` в HEX-строку фиксированной ширины в 8 символов.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(SingleToHex(1.0)); // Single -> HEX
                              // 0000803F
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="hextobyte"></a>

# `HexToByte` — HEX в Byte

## Синтаксис

```pascal
function HexToByte(Value: String): byte
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `String` | HEX-строка |

## Описание

Возвращает `Byte`, разобранный из HEX-строки.

> **Особенности:** Преобразует HEX-строку в `Byte`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(HexToByte('FF'))); // HEX -> Byte
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="hextoword"></a>

# `HexToWord` — HEX в Word

## Синтаксис

```pascal
function HexToWord(Value: String): Integer
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `String` | HEX-строка |

## Описание

Возвращает целое, разобранное из HEX-строки.

> **Особенности:** Преобразует HEX-строку в целое Word.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(HexToWord('FFFF'))); // HEX -> Word
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="hextolongword"></a>

# `HexToLongWord` — HEX в LongWord

## Синтаксис

```pascal
function HexToLongWord(Value: String): LongWord
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `String` | HEX-строка |

## Описание

Возвращает LongWord, разобранный из HEX-строки.

> **Особенности:** Преобразует HEX-строку в `LongWord`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(HexToLongWord('00000001'))); // HEX -> LongWord
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="hextoint"></a>

# `HexToInt` — HEX в Integer

## Синтаксис

```pascal
function HexToInt(Value: String): Integer
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `String` | HEX-строка |

## Описание

Возвращает `Integer`, разобранный из HEX-строки.

> **Особенности:** Преобразует HEX-строку в `Integer`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(HexToInt('00000001'))); // HEX -> Integer
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="hextoint64"></a>

# `HexToInt64` — HEX в Int64

## Синтаксис

```pascal
function HexToInt64(Value: String): Int64
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `String` | HEX-строка |

## Описание

Возвращает `Int64`, разобранный из HEX-строки.

> **Особенности:** Преобразует HEX-строку в `Int64`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(HexToInt64('0000000000000001'))); // HEX -> Int64
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="hextodouble"></a>

# `HexToDouble` — HEX в Double

## Синтаксис

```pascal
function HexToDouble(Value: String): Double
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `String` | HEX-строка |

## Описание

Возвращает `Double`, разобранный из HEX-строки.

> **Особенности:** Преобразует HEX-строку в `Double`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(HexToDouble(DoubleToHex(1.5)))); // HEX -> Double
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="hextosingle"></a>

# `HexToSingle` — HEX в Single

## Синтаксис

```pascal
function HexToSingle(Value: String): Single
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `String` | HEX-строка |

## Описание

Возвращает `Single`, разобранный из HEX-строки.

> **Особенности:** Преобразует HEX-строку в `Single`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(HexToSingle(SingleToHex(1.5)))); // HEX -> Single
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="strtohex"></a>

# `StrToHex` — Преобразование строки в HEX

## Синтаксис

```pascal
function StrToHex(S: String; CodePage: Integer): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `S` | `String` | Строка |
| `CodePage` | `Integer` | Кодовая страница |

## Описание

Возвращает HEX-строку для текста с учётом кодовой страницы.

> **Особенности:** Для заданной кодовой страницы используется `TSynAnsiConvert`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(StrToHex('A', 1251)); // строка -> HEX с кодовой страницей 1251
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---

<a id="hextostr"></a>

# `HexToStr` — Преобразование HEX в строку

## Синтаксис

```pascal
function HexToStr(Value: String; CodePage: Integer): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `String` | HEX-строка |
| `CodePage` | `Integer` | Кодовая страница |

## Описание

Возвращает текст, восстановленный из HEX-строки.

> **Особенности:** Для заданной кодовой страницы используется `TSynAnsiConvert`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(HexToStr(StrToHex('A', 1251), 1251)); // HEX -> строка с кодовой страницей
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCommon.pas`

---
