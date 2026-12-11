# Конструктор. Переменные среды, дополнительные функции

Среда Конструктора в каждый скрипт внедряет константы и переменные экземпляра плагина 
(`PluginName`, `CurrentState` и др. — см. ниже): их не объявляют в списке глобальных переменных.
Для скриптов веб-страниц среда Конструктора дополнительно внедряет объекты
`CoreConfig`, `Request`, `Response`.
Пользовательские глобальные переменные скрипты читают и пишут через `GetVarValue` / `SetVarValue`
(а также часто обращаются по имени напрямую: `Result_CURRENT_MASSA`, `modeAuto`).
Конечный автомат: переходы `smt.*` только вычисляют следующее состояние (`Result := …`);
эффекты — в `sme.*` / `cmd.*`.
Метаданные изменений переменных — в разделе «Конструктор. Функции глобальных переменных».

## Глобальные переменные среды Конструктора

В скриптах Конструктора среда автоматически предоставляет объекты и константы экземпляра плагина.
Их **не объявляют** в списке пользовательских глобальных перемнных — они уже есть в контексте выполнения.

| Имя | Тип / вид | Назначение |
|-----|-----------|------------|
| `CoreConfig` | `ICoreConfig` | Конфигурация ядра: пути, `Values[...]`, метаданные сообщений (в скриптах веб-страниц) |
| `Request` | `IWebServerRequest` | Текущий HTTP-запрос (в скриптах веб-страниц) |
| `Response` | `IWebServerResponse` | Формирование HTTP-ответа (в скриптах веб-страниц) |
| `PluginIndex` | `Integer` | Номер плагина; `1` для AutoScale1, `2` для AutoScale2 и т.д. |
| `PluginName` | `String` | Имя плагина; основа для имён сообщений (`PluginName + '.Command'`) и параметров конфигурации |
| `PluginCaption` | `String` | Отображаемое имя плагина (в т.ч. для шаблонов веб-страниц) |
| `CurrentState` | `String` | Текущее состояние конечного автомата |
| `CurrentStateCaption` | `String` | Отображаемое имя для текущего состояния |

Ниже — подробности методов объектов среды `CoreConfig`, `Request` и `Response`.

**Примеры из production-скриптов:**

```pascal
// Имя параметра конфигурации от экземпляра плагина
Result_OBJECT_NAME := GetConfigValue(PluginName + '.ObjectName');
// Имя команды от экземпляра плагина
LMsg := NewMessage(PluginName + '.GetParameters', Null);

// Запись настройки через объект среды
CoreConfig.Values[LOpts.Value(i).FullName] := LNewValue;

// Веб-страница из шаблона
LScope.PluginIndex := PluginIndex;
LScope.PluginName := PluginName;
LScope.PluginCaption := PluginCaption;
Response.ReturnPage('Control', LScope);

// Условие по состоянию конечного автомата
if CurrentState = 'ReadyWeighing' then
  ...
```

_Источник:_ уточнение тимлида (глобальные переменные среды Конструктора); подтверждение использования — пакеты `ScriptsAutoControl`, `ScriptsBunkerScale`, `ScriptsCraneScale`.


<a id="coreconfig"></a>

## `CoreConfig`

Глобальный объект среды `CoreConfig` (`ICoreConfig`): пути сервера/плагина, словарь параметров `Values` / `Defaults`, метаданные сообщений. В web-страницах к нему обращаются напрямую.

<a id="ticoreconfig-binpath"></a>

# `CoreConfig.BinPath` — Каталог исполняемых файлов сервера

## Синтаксис

```pascal
property BinPath: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. Каталог исполняемых файлов сервера.

> **Особенности:** Свойство `ICoreConfig.BinPath`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.BinPath у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.BinPath);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-datapath"></a>

# `CoreConfig.DataPath` — Каталог данных сервера

## Синтаксис

```pascal
property DataPath: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. Каталог данных сервера.

> **Особенности:** Свойство `ICoreConfig.DataPath`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.DataPath у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.DataPath);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-defaults"></a>

# `CoreConfig.Defaults` — Значение параметра конфигурации по умолчанию

## Синтаксис

```pascal
property Defaults[Name: String]: String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Имя параметра конфигурации |

## Описание

Возвращает значение типа `String`. Значение конфигурации по умолчанию.

> **Особенности:** Индексное свойство `Defaults[Name]` — значение по умолчанию для параметра с именем `Name`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.Defaults у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.Defaults['Core.Language']);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-logpath"></a>

# `CoreConfig.LogPath` — Каталог логов

## Синтаксис

```pascal
property LogPath: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. Каталог логов.

> **Особенности:** Свойство `ICoreConfig.LogPath.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.LogPath у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.LogPath);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-logverbose"></a>

# `CoreConfig.LogVerbose` — Подробный режим логирования

## Синтаксис

```pascal
property LogVerbose: Boolean
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `Boolean`. Подробный режим логирования.

> **Особенности:** Свойство `ICoreConfig.LogVerbose`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.LogVerbose у объекта интерфейса (см. сведения выше).
  DebugLog(_ToStr(CoreConfig.LogVerbose));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="ticoreconfig-msgfortype"></a>

# `CoreConfig.MsgForType` — Имена сообщений по типу содержимого

## Синтаксис

```pascal
property MsgForType[Name: String; IsCommand: Variant]: String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Тип данных сообщения, например `application/flag-bool` |
| `IsCommand` | `Variant` | Признак команды (`True`, `False` или `Unassigned` если не важно) |

## Описание

Возвращает значение типа `String`. JSON-массив с описаниями сообщений вида `["n":"Core.ConfigReset (Выполнен сброс конфигурации)","v":"Core.ConfigReset"]`.

> **Особенности:** Индексное свойство `MsgForType[ContentType, IsCommand]`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.MsgForType у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.MsgForType['application/flag-bool', False]);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-msginfo"></a>

# `CoreConfig.MsgInfo` — Описание сообщения

## Синтаксис

```pascal
property MsgInfo[Name: String]: String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Имя сообщения |

## Описание

Возвращает значение типа `String`. JSON-объект с описанием сообщения.

```json
{
  "MsgName": "Core.ConfigReset",
  "ContentType": "application/flag-bool",
  "Description": "Выполнен сброс конфигурации",
  "IsCommand": false,
  "IsRemote": false,
  "IsPlugin": false
}
```

> **Особенности:** Индексное свойство `MsgInfo[MsgName]` — информация о сообщении; при изменении отправляется системное сообщение `Core.MsgInfoChanged`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.MsgInfo у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.MsgInfo['Core.ConfigReset']);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-msginfos"></a>

# `CoreConfig.MsgInfos` — Сводная информация о сообщениях

## Синтаксис

```pascal
property MsgInfos: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. JSON-массив с информацией о сообщениях.

> **Особенности:** Свойство `MsgInfos`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.MsgInfos у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.MsgInfos);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-msgnames"></a>

# `CoreConfig.MsgNames` — Имена сообщений

## Синтаксис

```pascal
property MsgNames: Variant
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `Variant`. Массив имен сообщений.

> **Особенности:** Свойство `MsgNames` — перечень имён сообщений.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.MsgNames у объекта интерфейса (см. сведения выше).
  DebugLog(_ToStr(CoreConfig.MsgNames));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-mypath"></a>

# `CoreConfig.MyPath` — Каталог текущего плагина

## Синтаксис

```pascal
property MyPath: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. Каталог текущего плагина.

> **Особенности:** Свойство `MyPath`; от него разрешаются относительные пути файловых функций скрипта.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.MyPath у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.MyPath);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="ticoreconfig-pluginoptsdocjson"></a>

# `CoreConfig.PluginOptsDocJson` — JSON-объект с описанием параметров конфигурации плагина

## Синтаксис

```pascal
property PluginOptsDocJson[PluginName: String]: String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `PluginName` | `String` | Имя плагина |

## Описание

Возвращает значение типа `String`. JSON-объект с описанием параметров конфигурации плагина.

> **Особенности:** Индексное свойство `PluginOptsDocJson[PluginName]`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.PluginOptsDocJson у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.PluginOptsDocJson['AutoScale1']);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-pluginpath"></a>

# `CoreConfig.PluginPath` — Каталог плагинов

## Синтаксис

```pascal
property PluginPath: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. Каталог плагинов.

> **Особенности:** Свойство `ICoreConfig.PluginPath`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.PluginPath у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.PluginPath);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-roles"></a>

# `CoreConfig.Roles` — Роли сервера

## Синтаксис

```pascal
property Roles: Variant
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `Variant`. Массив ролей сервера.

> **Особенности:** Свойство `Roles`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.Roles у объекта интерфейса (см. сведения выше).
  DebugLog(_ToStr(CoreConfig.Roles));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-serveraddr"></a>

# `CoreConfig.ServerAddr` — Адрес сервера

## Синтаксис

```pascal
property ServerAddr: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. Адрес сервера из файла конфигурации `EventServer.ini`.

> **Особенности:** Свойство `ServerAddr`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.ServerAddr у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.ServerAddr);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-serverport"></a>

# `CoreConfig.ServerPort` — Порт сервера

## Синтаксис

```pascal
property ServerPort: Integer
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `Integer`. Порт сервера из файла конфигурации `EventServer.ini`.

> **Особенности:** Свойство `ServerPort`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.ServerPort у объекта интерфейса (см. сведения выше).
  DebugLog(_ToStr(CoreConfig.ServerPort));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-url"></a>

# `CoreConfig.URL` — Базовый URL сервера

## Синтаксис

```pascal
property URL: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. Базовый URL сервера.

> **Особенности:** Свойство `URL`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.URL у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.URL);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="ticoreconfig-values"></a>

# `CoreConfig.Values` — Значение параметра конфигурации

## Синтаксис

```pascal
property Values[Name: String]: String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Имя параметра конфигурации |

## Описание

Возвращает значение типа `String`. Значение параметра конфигурации.

> **Особенности:** Индексное свойство `Values[Name]` — чтение/запись параметра конфигурации. Глобальные `GetConfig*` читают тот же слой через `CoreConfig.Values`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства ICoreConfig.Values у объекта интерфейса (см. сведения выше).
  DebugLog(CoreConfig.Values['Core.Language']);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="request"></a>

## `Request`

Глобальный объект среды `Request` (`IWebServerRequest`): текущий HTTP-запрос страницы плагина. Доступен в web-скриптах (`web.*`). Параметры формы/запроса — через `Input` / `InputStr` / `InputArr`.

<a id="tiwebserverrequest-cookie"></a>

# `Request.Cookie` — Получить cookie запроса

## Синтаксис

```pascal
function Cookie(Name: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Имя cookie запроса |

## Описание

Возвращает значение типа `String`. Cookie запроса.

> **Особенности:** Чтение cookie по имени.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  c: String;
begin
  c := Request.Cookie('id'); // см. параметры и сведения выше
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverrequest-header"></a>

# `Request.Header` — Получить заголовок запроса

## Синтаксис

```pascal
function Header(Name: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Имя HTTP-заголовка запроса |

## Описание

Возвращает значение типа `String`. Заголовок запроса.

> **Особенности:** Чтение HTTP-заголовка по имени.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  h: String;
begin
  h := Request.Header('Authorization'); // см. параметры и сведения выше
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverrequest-input"></a>

# `Request.Input` — Получить параметр запроса

## Синтаксис

```pascal
function Input(Name: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Имя параметра запроса |

## Описание

Возвращает значение типа `Variant`. Параметр запроса.

> **Особенности:** Параметр HTTP-запроса по имени (`Variant`).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  r: Variant;
begin
  r := Request.Input('Enable'); // см. параметры и сведения выше
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverrequest-inputarr"></a>

# `Request.InputArr` — Параметр-массив

## Синтаксис

```pascal
function InputArr(Name: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Имя параметра запроса |

## Описание

Возвращает значение типа `Variant`. Параметр-массив.

> **Особенности:** Параметр запроса как массив значений.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  r: Variant;
begin
  r := Request.InputArr('Options'); // см. параметры и сведения выше
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverrequest-inputstr"></a>

# `Request.InputStr` — Строковый параметр

## Синтаксис

```pascal
function InputStr(Name: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Имя параметра запроса |

## Описание

Возвращает значение типа `String`. Строковый параметр.

> **Особенности:** Параметр запроса как строка.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  r: String;
begin
  r := Obj.InputStr('Caption'); // см. параметры и сведения выше
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverrequest-tojson"></a>

# `Request.ToJson` — JSON-объект с параметрами запроса

## Синтаксис

```pascal
function ToJson: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. JSON-объект с параметрами запроса.

> **Особенности:** Вызывает `IWebServerRequest.ToJSON`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  r: String;
begin
  r := Request.ToJson(); // см. параметры и сведения выше
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="tiwebserverrequest-currentuser"></a>

# `Request.CurrentUser` — Текущий авторизованный пользователь

## Синтаксис

```pascal
property CurrentUser: IUser
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `IUser`. Текущий пользователь.

> **Особенности:** Пользователь сессии / авторизации запроса; используется в проверках доступа.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства IWebServerRequest.CurrentUser у объекта интерфейса (см. сведения выше).
  DebugLog(Request.CurrentUser.Name);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverrequest-method"></a>

# `Request.Method` — HTTP-метод

## Синтаксис

```pascal
property Method: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. HTTP-метод.

> **Особенности:** Метод запроса (GET, POST, …).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства IWebServerRequest.Method у объекта интерфейса (см. сведения выше).
  DebugLog(Request.Method);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverrequest-page"></a>

# `Request.Page` — Имя страницы

## Синтаксис

```pascal
property Page: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. Имя страницы.

> **Особенности:** Имя зарегистрированной страницы плагина.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства IWebServerRequest.Page у объекта интерфейса (см. сведения выше).
  DebugLog(Request.Page);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverrequest-uri"></a>

# `Request.URI` — URI запроса

## Синтаксис

```pascal
property URI: String
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `String`. URI запроса.

> **Особенности:** URI входящего запроса.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // Чтение свойства TIWebServerRequest.URI у объекта интерфейса (см. сведения выше).
  DebugLog(Request.URI);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="response"></a>

## `Response`

Глобальный объект среды `Response` (`IWebServerResponse`): формирование HTTP-ответа. `ReturnPage` строит HTML по шаблону из `Views` плагина; `ReturnText` / `ReturnError` / `ReturnBlob` — текстовый, ошибочный и двоичный ответы.

<a id="tiwebserverresponse-redirect"></a>

# `Response.Redirect` — Перенаправление

## Синтаксис

```pascal
procedure Redirect(PageName: String)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `PageName` | `String` | Имя страницы для перенаправления |

## Описание

Перенаправление.

> **Особенности:** Перенаправление на указанную страницу.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  Response.Redirect('Default'); // см. параметры и сведения выше
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverresponse-returnblob"></a>

# `Response.ReturnBlob` — Двоичный ответ

## Синтаксис

```pascal
procedure ReturnBlob(Blob: Variant; Status: Integer)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Blob` | `Variant` | Блоб с данными ответа (`IBlob`) |
| `Status` | `Integer` | HTTP-статус |

## Описание

Двоичный ответ.

> **Особенности:** Отдаёт двоичные данные с HTTP-статусом; скриптовый аналог метода `ReturnData`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  PHOTO1: Variant;
begin
  PHOTO1 := GetBlob(TrafficJournalName, Result_DocId, 'PHOTO1');
  Response.ReturnBlob(PHOTO1, 200); // см. параметры и сведения выше
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/functions.txt`

---

<a id="tiwebserverresponse-returnerror"></a>

# `Response.ReturnError` — Страница ошибки

## Синтаксис

```pascal
procedure ReturnError(Text: String; Status: Integer)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Text` | `String` | Описание ошибки; страница строится по шаблону `Error.html` |
| `Status` | `Integer` | HTTP-статус |

## Описание

Страница ошибки.

> **Особенности:** Формирует страницу ошибки по шаблону `Error.html` внутри общего каркаса сайта.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  Response.ReturnError('Ошибка обработки запроса', 500);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`

---

<a id="tiwebserverresponse-returnpage"></a>

# `Response.ReturnPage` — Ответ HTML-страницей

## Синтаксис

```pascal
procedure ReturnPage(Name: String; InputJSON: Variant)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Имя HTML-шаблона в папке Views плагина |
| `InputJSON` | `Variant` | Данные для шаблона основной части страницы |

## Описание

Ответ HTML-страницей.

> **Особенности:** Строит страницу по шаблону из папки `Views` плагина и встраивает в основной шаблон сайта; параметры передаются в шаблон. В шаблоне можно подключать partials, например `{{>header}}`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // шаблон из Views плагина; InputJSON — данные для шаблона
  Response.ReturnPage('Kiosk', _ObjEx(['Title', 'Готовность']));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`

---

<a id="tiwebserverresponse-returntext"></a>

# `Response.ReturnText` — Текстовый HTTP-ответ

## Синтаксис

```pascal
procedure ReturnText(Text, ContentType: String; Status: Integer)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Text` | `String` | Текст ответа |
| `ContentType` | `String` | Тип содержимого; например `text/plain` или `application/json` |
| `Status` | `Integer` | HTTP-статус |

## Описание

Текстовый HTTP-ответ.

> **Особенности:** Задаёт полный текст ответа, Content-Type и HTTP-статус. Текстовые ответы и шаблоны ожидаются в UTF-8.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  Response.ReturnText('{"ok":true}', 'application/json', 200);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`

---

<a id="tiwebserverresponse-setcookie"></a>

# `Response.SetCookie` — Установка cookie

## Синтаксис

```pascal
procedure SetCookie(Name, Value: String; Expires: TDateTime)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Name` | `String` | Имя cookie |
| `Value` | `String` | Значение cookie |
| `Expires` | `TDateTime` | Срок действия cookie; если не нужно, то `0` |

## Описание

Установка cookie.

> **Особенности:** Задаёт cookie ответа, опционально со сроком действия.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  Response.SetCookie('id', 'ABC', 0); // см. параметры и сведения выше
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverresponse-setheader"></a>

# `Response.SetHeader` — Установка заголовка

## Синтаксис

```pascal
procedure SetHeader(Value: String)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Value` | `String` | Строка HTTP-заголовка ответа |

## Описание

Установка заголовка.

> **Особенности:** Добавляет/задаёт заголовок HTTP-ответа.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  Response.SetHeader('Content-Disposition: attachment; filename=data.json'); // см. параметры и сведения выше
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/PluginAPI_TLB.pas`

---

<a id="tiwebserverresponse-cachecontrol"></a>

# `Response.CacheControl` — Флаги кэширования ответа

## Синтаксис

```pascal
property CacheControl: Integer
```

## Параметры

_Параметры отсутствуют._

## Описание

Возвращает значение типа `Integer`. Флаги кэширования ответа.

```pascal
WebPageCacheControlNoETag = $00001000;
WebPageCacheControlNoCache = $00002000;
WebPageCacheControlPrivate = $00004000;
WebPageCacheControlAgeMinute = $00010000;
WebPageCacheControlAgeHour = $00020000;
WebPageCacheControlAgeDay = $00030000;
WebPageCacheControlAgeWeek = $00040000;
```

> **Особенности:** Соответствует `WebPageOptionsType` / флагам вроде `WebPageCacheControlNoCache`, `WebPageCacheControlAgeDay` и др.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  Response.CacheControl := $00002000; // WebPageCacheControlNoCache
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/PluginAPI_desc.txt`; `Материалы для документации/source/PluginAPI_TLB.pas`

---
