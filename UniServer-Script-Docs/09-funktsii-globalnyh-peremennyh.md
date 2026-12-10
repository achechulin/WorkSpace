# Конструктор. Функции глобальных переменных

Чтение и запись глобальной переменной.
Метаданные изменений глобальных переменных конструктора: время последнего изменения (`GetVarModTime`), счётчик (`GetVarModCount`) и частота (`GetVarModFreq`). В ScriptsCraneScale / BunkerScale их используют для таймаутов авторежима и мониторинга канала массы. При отсутствии переменной с указанным именем функции вызывают исключение. Чтение/запись значений — в разделе Конструктора (`GetVarValue` / `SetVarValue`).


<a id="getvarvalue"></a>

# `GetVarValue` — Чтение глобальной переменной

## Синтаксис

```pascal
function GetVarValue(Name: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | имя глобальной переменной Конструктора (по `fsCoreScript.pas`) |

## Описание

Возвращает значение глобальной переменной Конструктора по имени.

> **Особенности:** Работает с глобальной переменной; при отсутствии переменной генерируется исключение.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  v: Variant;
begin
  v := GetVarValue('Counter'); // прочитать глобальную переменную плагина
  DebugLog(v);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`

---

<a id="setvarvalue"></a>

# `SetVarValue` — Запись глобальной переменной

## Синтаксис

```pascal
procedure SetVarValue(Name: String; Value: Variant)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | имя глобальной переменной Конструктора (по `fsCoreScript.pas`) |
| `Value` | `Variant` | новое значение переменной (по RTTI / `fsCoreScript.pas`) |

## Описание

Записывает значение в глобальную переменную Конструктора по имени.

> **Особенности:** Работает с глобальной переменной; при отсутствии переменной генерируется исключение.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  SetVarValue('Counter', 1); // записать значение в глобальную переменную
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`

---

<a id="getvarmodtime"></a>

# `GetVarModTime` — Время изменения глобальной переменной

## Синтаксис

```pascal
function GetVarModTime(Name: String): TDateTime
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | имя глобальной переменной Конструктора (по `fsCoreScript.pas`) |

## Описание

Возвращает время последнего изменения глобальной переменной Конструктора.

> **Особенности:** Работает с глобальной переменной; при отсутствии переменной генерируется исключение. Время последнего изменения глобальной переменной; при отсутствии имени — исключение. В ScriptsCraneScale: `MillisecondsBetween(GetVarModTime('CurrentState'), Now())` для таймаута авторежима.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  LTimeOut, LLimit: Integer;
begin
  // ScriptsCraneScale wrk.AutoWeighingControl
  if modeAuto and (CurrentState = 'ReadyWeighing') then begin
    LTimeOut := MillisecondsBetween(GetVarModTime('CurrentState'), Now());
    LLimit := GetConfigIntDef(PluginName + '.AutoModeTimeOut', 5) * 1000;
    if LTimeOut > LLimit then
      SendMsg(NewMessage(PluginName + '.StartWeighing', ''), 2000);
  end;
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`; `Материалы для документации/Скрипты/ScriptsCraneScale`

---

<a id="getvarmodcount"></a>

# `GetVarModCount` — Счётчик изменений глобальной переменной

## Синтаксис

```pascal
function GetVarModCount(Name: String): Integer
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | имя глобальной переменной Конструктора (по `fsCoreScript.pas`) |

## Описание

Возвращает счётчик изменений глобальной переменной Конструктора.

> **Особенности:** Работает с глобальной переменной; при отсутствии переменной генерируется исключение.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(GetVarModCount('Counter'))); // счётчик изменений
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`

---

<a id="getvarmodfreq"></a>

# `GetVarModFreq` — Частота изменений глобальной переменной

## Синтаксис

```pascal
function GetVarModFreq(Name: String): Double
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | имя глобальной переменной Конструктора (по `fsCoreScript.pas`) |

## Описание

Возвращает частоту изменений глобальной переменной Конструктора.

> **Особенности:** Работает с глобальной переменной; при отсутствии переменной генерируется исключение. Частота изменений глобальной переменной; в ScriptsBunkerScale — мониторинг канала массы.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // ScriptsBunkerScale: частота обновления канала массы
  DebugLog(_ToStr(GetVarModFreq('Result_CURRENT_MASSA')));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`; `Материалы для документации/Скрипты/ScriptsBunkerScale`

---
