# Сервер. Параметры настроек

`GetConfigValue` и типизированные `GetConfig*Def` читают параметры сервера по имени
(например `Core.ServerID` или `PluginName + '.ObjectName'`).
Для чтения/записи настроек в скриптах Конструктора можно использовать `CoreConfig.Values[...]`
(см. раздел Конструктора).

<a id="getconfigvalue"></a>

# `GetConfigValue` — Прочитать значение параметра настройки по наименованию

## Синтаксис

```pascal
function GetConfigValue(Name: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Строка с именем параметра настройки |

## Описание

Возвращает значение параметра настройки сервера по имени.

> **Особенности:** Читает конфигурацию по имени.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  x: Variant; // значение настройки
begin
  x := GetConfigValue('Core.ServerID'); // прочитать параметр по имени
  DebugLog(x);                          // вывести прочитанное значение в лог
end
```

</details>

_Источники сведений:_ `Материалы для документации/functions.txt`; `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="getconfigfloatdef"></a>

# `GetConfigFloatDef` — Чтение `Double` с значением по умолчанию

## Синтаксис

```pascal
function GetConfigFloatDef(Name: String; DefValue: Double): Double
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Строка с именем параметра настройки |
| `DefValue` | `Double` | Значение по умолчанию |

## Описание

Возвращает параметр конфигурации как `Double` либо значение по умолчанию.

> **Особенности:** Читает `CoreConfig.Values` и применяет преобразование с `DefValue`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  v: Double;
begin
  v := GetConfigFloatDef('SomeFloat', 0.0); // читать Double с значением по умолчанию
  DebugLog(_ToStr(v));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`

---

<a id="getconfigintdef"></a>

# `GetConfigIntDef` — Чтение `Integer` с значением по умолчанию

## Синтаксис

```pascal
function GetConfigIntDef(Name: String; DefValue: Integer): Integer
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Строка с именем параметра настройки |
| `DefValue` | `Integer` | Значение по умолчанию |

## Описание

Возвращает параметр конфигурации как `Integer` либо значение по умолчанию.

> **Особенности:** Читает `CoreConfig.Values` и применяет преобразование с `DefValue`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  v: Integer;
begin
  v := GetConfigIntDef('SomeInt', 0); // читать Integer с значением по умолчанию
  DebugLog(_ToStr(v));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`

---

<a id="getconfigbooldef"></a>

# `GetConfigBoolDef` — Чтение `Boolean` с значением по умолчанию

## Синтаксис

```pascal
function GetConfigBoolDef(Name: String; DefValue: Boolean): Boolean
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Строка с именем параметра настройки |
| `DefValue` | `Boolean` | Значение по умолчанию |

## Описание

Возвращает параметр конфигурации как `Boolean` либо значение по умолчанию.

> **Особенности:** Читает `CoreConfig.Values` и применяет преобразование с `DefValue`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  v: Boolean;
begin
  v := GetConfigBoolDef('SomeBool', False); // читать Boolean с значением по умолчанию
  DebugLog(_ToStr(v));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`

---
