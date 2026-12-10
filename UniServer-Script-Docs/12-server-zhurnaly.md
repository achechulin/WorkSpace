# Сервер. Универсальные журналы/справочники

Универсальные журналы — постоянное хранилище бизнес-данных UniServer (взвешивания, справочники, связанные документы).
Скрипт обращается к журналу по имени.
`GetRecord` / `GetRecords` читают, `SetRecord` сохраняет документ.
Варианты `*NT` выполняют изменение без запуска триггеров;
`Async*` ставят операцию в очередь без ожидания.
`GetQuery` — SQL запрос с синтаксисом SQLite;
`GetQueryEx` — SQL запрос с синтаксисом внешней БД.
Связи (`SetLink*` / `DeleteLinks*`, типы SLAVE/MASTER/LINK) и вложения (`SetBlob`) дополняют документ.
Триггеры `On*` и процедуры `Proc_*` (вызов через `ExecProc`) задают бизнес-логику журнала.

## Паттерны журналов

Контекст триггеров и процедур журнала:

| Идентификатор | Роль |
|---------------|------|
| `JournalName` | Имя текущего журнала |
| `NewDoc` / `OldDoc` | Документ до/после изменения |
| `UpdatedProps` | Набор изменённых полей; проверка `UpdatedProps.Exists('FIELD')` |
| `Args` | Аргументы хранимой процедуры |
| `Result` | Возвращаемое значение триггера/процедуры (`OnBefore*` обычно `Result := True`) |

**Sync vs Async / NT**

- `*NT` — без триггеров (антирекурсия при каскадах).
- `Async*` — не блокировать `OnAfterUpdate`.
- `AsyncSetRecord` (без NT) — когда нужно, чтобы сработали триггеры (уведомление AutoScale о `Doc_Link`).

**Связи:** `SLAVE` (отвес→документ), `MASTER` (документ→отвес), `LINK` (отвес↔отвес).

**Хранимые процедуры:** файл `Proc_Name.pas` → вызов `ExecProc(JournalName, 'Name', Args)`.


<a id="getquery"></a>

# `GetQuery` — SQL-запрос к журналу с синтаксисом SQLite

## Синтаксис

```pascal
function GetQuery(Journal, SQL: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `SQL` | `String` | SQL-запрос; синтаксис SQLite |

## Описание

Возвращает результат SQL-запроса к БД журнала.

> **Особенности:** Использует синтаксис SQLite; имя таблицы журнала всегда `Journal`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(GetQuery('WeighingJournal', 'SELECT MAX(RowID) FROM Journal'))); // SQL к журналу
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="getqueryex"></a>

# `GetQueryEx` — SQL-запрос к журналу с синтаксисом внешней БД

## Синтаксис

```pascal
function GetQueryEx(Journal, SQL: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `SQL` | `String` | SQL-запрос; синтаксис внешней БД |

## Описание

Возвращает результат SQL-запроса к БД журнала.

> **Особенности:** Предназначен для выполнения запроса к внешней базе данных; имя таблицы журнала задается в настройках.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(GetQueryEx('WeighingJournal', 'SELECT MAX(ID) FROM Weighing'))); // SQL к внешней БД
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="getrecord"></a>

# `GetRecord` — Чтение записи журнала

## Синтаксис

```pascal
function GetRecord(Journal, Code: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Code` | `String` | Идентификатор записи CODE |

## Описание

Возвращает документ записи журнала по `CODE`.

> **Особенности:** Получает запись по идентификатору `CODE`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  Doc: Variant;
begin
  Doc := GetRecord('WeighingJournal',
    '14AC7DC151624030AC406C9ADA5DE1C0'); // запись по CODE
  DebugLog(Doc.NUMB_TS);                 // поле записи
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="getrecords"></a>

# `GetRecords` — Поиск записей журнала

## Синтаксис

```pascal
function GetRecords(Journal: String; Args: Variant): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Args` | `Variant` | Объект: Filter (поля и операторы NotEqual/Range/OR), SortField, SortDesc, FirstRow, MaxRows |

## Описание

Возвращает набор записей журнала по параметрам поиска.

> **Особенности:** В `Args` используются поля `Filter`, `SortField`, `SortDesc`, `FirstRow`, `MaxRows`. В `Args` используются `Filter`, `SortField`, `SortDesc`, `FirstRow`, `MaxRows` (ScriptsJournal / EventScript ODT). В `Filter` поддерживаются равенство полей, операторы `NotEqual`, `Range` (с `_ArrEx([from, to])`), вложенный `OR` через `_ObjEx`. Пустой результат удобно проверять как `_ToStr(Docs) <> '[]'` и/или `Docs._Count > 0`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  Args, Docs, Doc: Variant;
begin
  // ScriptsJournal: NotEqual + Range + FirstRow/MaxRows
  Args := _ObjEx([
    'Filter', _ObjEx([
      'NUMB_TS', 'A999AB45',
      'CODE', _ObjEx(['NotEqual', 'D307EB...']),
      'DATETIME_CREATE', _ObjEx(['Range', _ArrEx([
        DateTimeToIso8601(IncHour(Now(), -48)),
        DateTimeToIso8601(Now())
      ])]),
      'DELETED', 0
    ]),
    'SortField', 'DATETIME_CREATE',
    'SortDesc', True,
    'FirstRow', 0,
    'MaxRows', 1
  ]);
  Docs := GetRecords(JournalName, Args);
  if Docs._Count > 0 then
    Doc := Docs.Value(0);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/Скрипты/ScriptsJournal`; `Материалы для документации/Скрипты/ScriptsAutoControl`

---

<a id="setrecord"></a>

# `SetRecord` — Сохранение записи журнала

## Синтаксис

```pascal
function SetRecord(Journal: String; Doc: Variant): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Doc` | `Variant` | Документ записи (JSON-объект); для обновления записи может содержать CODE |

## Описание

Возвращает код сохранённой записи журнала.

> **Особенности:** Перед отправкой удаляет поле `DBID` из документа. Возвращает код записи; в ScriptsAutoControl результат кладут в `Result_CODE` / `Msg.Result`. После сохранения часто вызывают `SetBlob(Journal, Code, Field, Blob)` для фото (ScriptsAutoControl / ScriptsCraneScale).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  LNewDoc: Variant;
  LCode: String;
begin
  LNewDoc := _Obj();
  LNewDoc.CODE := Result_DocId;
  LNewDoc.NUMB_TS := Result_NUMB_TS;
  LCode := SetRecord(TrafficJournalName, LNewDoc); // ScriptsAutoControl
  if not IsEmpty(Result_PHOTO1) then
    SetBlob(TrafficJournalName, Result_DocId, 'PHOTO1', Result_PHOTO1);
  Msg.Result := True;
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`; `Материалы для документации/Скрипты/ScriptsAutoControl`; `Материалы для документации/Скрипты/ScriptsCraneScale`

---

<a id="setrecordnt"></a>

# `SetRecordNT` — Сохранение записи журнала без запуска триггеров

## Синтаксис

```pascal
function SetRecordNT(Journal: String; Doc: Variant): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Doc` | `Variant` | Документ записи (JSON-объект) |

## Описание

Возвращает код записи, сохранённой без запуска триггеров.

> **Особенности:** Выполняет изменение записи без запуска триггеров. Без запуска триггеров журнала — для антирекурсии при каскадных правках.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  LDocID: String;
begin
  // ScriptsJournal Proc_SetSlaveDoc — без триггеров DocsJournal
  LDocID := SetRecordNT('DocsJournal', LNewDocument);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/Скрипты/ScriptsJournal`

---

<a id="getview"></a>

# `GetView` — Получить данные представления

## Синтаксис

```pascal
function GetView(Journal, Name: String; Params, Filter: Variant; SortField: String; SortDesc: Boolean; FirstRow, MaxRows: Integer): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Name` | `String` | Имя представления|
| `Params` | `Variant` | Параметры представления |
| `Filter` | `Variant` | Фильтр представления |
| `SortField` | `String` | Поле сортировки |
| `SortDesc` | `Boolean` | Сортировка по убыванию |
| `FirstRow` | `Integer` | Смещение первой строки |
| `MaxRows` | `Integer` | Максимум строк |

## Описание

Возвращает данные именованного представления журнала.

> **Особенности:** Получает данные именованного представления журнала.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(GetView('WeighingJournal', 'Test',
    _ArrEx(['CODE', '']), Null, '', False, 0, 100)));
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/source/fsCoreScript.pas`; `Материалы для документации/functions.txt`

---

<a id="execproc"></a>

# `ExecProc` — Выполнить хранимую процедуру журнала

## Синтаксис

```pascal
function ExecProc(Journal, Name: String; Args: Variant): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Bмя журнала |
| `Name` | `String` | Bмя процедуры |
| `Args` | `Variant` | Аргументы |

## Описание

Возвращает результат выполнения хранимой процедуры журнала.

> **Особенности:** Выполняет хранимую процедуру журнала. Вызывает хранимую процедуру журнала; имя без префикса файла `Proc_` (файл `Proc_SetSlaveDoc` → `'SetSlaveDoc'`). В ScriptsJournal аргументы передают как `_ObjEx([...])`. Синхронный вызов из триггеров `OnBefore*` / процедур; для фона после update — `AsyncExecProc`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
var
  LDocID: String;
begin
  // ScriptsJournal: имя без Proc_; аргументы — объект
  LDocID := ExecProc(JournalName, 'SetSlaveDoc',
    _ObjEx(['CODE', Args.CODE, 'NAME', 'DOC1', 'CAPTION', 'Документ']));
  DebugLog(LDocID);
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/_odt_extract/EventScript_desc.txt`; `Материалы для документации/Скрипты/ScriptsJournal`

---

<a id="getblobs"></a>

# `GetBlobs` — Получить список блобов записи

## Синтаксис

```pascal
function GetBlobs(Journal, Code: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Ммя журнала |
| `Code` | `String` | CODE записи |

## Описание

Возвращает набор блобов (изображения, данные графиков) записи журнала.

> **Особенности:** Возвращает блобы (Blob) записи журнала по CODE.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(GetBlobs(TrafficJournalName, Result_DocId))); // все блобы записи
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`

---

<a id="getblob"></a>

# `GetBlob` — Чтение блоба

## Синтаксис

```pascal
function GetBlob(Journal, Code, Name: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Code` | `String` | CODE записи  |
| `Name` | `String` | Имя блоба, например PHOTO1 |

## Описание

Возвращает содержимое блоба для записи в виде объекта `IBlob`.
Этот объект можно использовать в вызовах `SetBlob`, `NewMessageEx` и `ReturnBlob`.

> **Особенности:** Читает именованное вложение записи по журналу, CODE и имени поля.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // зеркало SetBlob из ScriptsAutoControl
  Result_PHOTO1 := GetBlob(TrafficJournalName, Result_DocId, 'PHOTO1');
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`; `Материалы для документации/Скрипты/ScriptsAutoControl`

---

<a id="setblob"></a>

# `SetBlob` — Запись блоба

## Синтаксис

```pascal
procedure SetBlob(Journal, Code, Name: String; Blob: Variant)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Code` | `String` | CODE записи |
| `Name` | `String` | Имя блоба, например PHOTO1 |
| `Blob` | `Variant` | Данные блоба |

## Описание

Сохраняет блоб для записи журнала.

> **Особенности:** Сохраняет именованное вложение записи. Пишет именованное вложение записи после `SetRecord`; перед вызовом проверяют `not IsEmpty(Blob)` (ScriptsAutoControl). Аргументы: журнал, CODE записи, имя поля (например `PHOTO1`), данные Blob.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // ScriptsAutoControl после SetRecord
  if not IsEmpty(Result_PHOTO1) then
    SetBlob(TrafficJournalName, Result_DocId, 'PHOTO1', Result_PHOTO1);
end
```

</details>

_Источники сведений:_ `Материалы для документации/Скрипты/ScriptsAutoControl`; `Материалы для документации/Скрипты/ScriptsCraneScale`

---

<a id="setlink"></a>

# `SetLink` — Создание связи

## Синтаксис

```pascal
function SetLink(Journal, Code, Name, Caption, LinkJournal, LinkType, Link: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Журнал исходной записи |
| `Code` | `String` | CODE исходной записи |
| `Name` | `String` | Имя/ключ связи, например DOC1 |
| `Caption` | `String` | Отображаемое имя связи, например «Документ» |
| `LinkJournal` | `String` | Журнал связанной записи |
| `LinkType` | `String` | Тип связи: SLAVE / MASTER / LINK |
| `Link` | `String` | CODE связанной записи |

## Описание

В случае успеха возвращает CODE исходной записи.

> **Особенности:** Создаёт связь записи с другой записью/журналом. Создаёт связь записи с записью другого (или того же) журнала **с** запуском триггеров. В ScriptsJournal чаще `SetLinkNT`; аргументы те же: `LinkType` = `SLAVE` / `MASTER` / `LINK`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // как SetLinkNT (ScriptsJournal), но с запуском триггеров
  SetLink(JournalName, NewDoc.CODE, 'DOC1', 'Документ',
    'DocsJournal', 'SLAVE', NewDoc.Doc_Link);
end
```

</details>

_Источники сведений:_ `Материалы для документации/Скрипты/ScriptsJournal`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="setlinknt"></a>

# `SetLinkNT` — Создание связи без запуска триггеров

## Синтаксис

```pascal
function SetLinkNT(Journal, Code, Name, Caption, LinkJournal, LinkType, Link: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Журнал исходной записи |
| `Code` | `String` | CODE исходной записи |
| `Name` | `String` | Имя/ключ связи, например DOC1 |
| `Caption` | `String` | Отображаемое имя связи, например «Документ» |
| `LinkJournal` | `String` | Журнал связанной записи |
| `LinkType` | `String` | Тип связи: SLAVE / MASTER / LINK |
| `Link` | `String` | CODE связанной записи |

## Описание

В случае успеха возвращает CODE исходной записи.

> **Особенности:** Создаёт связь без запуска триггеров. Как `SetLink`, но без запуска триггеров — типичный вызов из `OnAfterUpdate` (ScriptsJournal). Пример: `SetLinkNT(JournalName, CODE, 'DOC1', 'Документ', 'DocsJournal', 'SLAVE', Doc_Link)`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // ScriptsJournal: отвес → DocsJournal (SLAVE) и обратно (MASTER)
  SetLinkNT(JournalName, NewDoc.CODE, 'DOC1', 'Документ',
    'DocsJournal', 'SLAVE', NewDoc.Doc_Link);
  SetLinkNT('DocsJournal', NewDoc.Doc_Link,
    'Weighing' + NewDoc.TYPMASSA, NewDoc.TYPMASSACAPTION,
    JournalName, 'MASTER', NewDoc.CODE);
end
```

</details>

_Источники сведений:_ `Материалы для документации/Скрипты/ScriptsJournal`

---

<a id="getlink"></a>

# `GetLink` — Чтение связи

## Синтаксис

```pascal
function GetLink(Journal, Code, Name: String): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Code` | `String` | CODE записи |
| `Name` | `String` | Имя связи |

## Описание

Возвращает данные связи для записи по имени.

> **Особенности:** Возвращает данные связи по имени. Возвращает данные связи по имени (`Name`, как в `SetLink*`).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(GetLink(JournalName, NewDoc.CODE, 'DOC1'))); // связь по имени
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`; `Материалы для документации/Скрипты/ScriptsJournal`

---

<a id="getlink-link"></a>

# `GetLink_Link` — Идентификатор связанной записи

## Синтаксис

```pascal
function GetLink_Link(Journal, Code, Name: String): String
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Code` | `String` | CODE записи |
| `Name` | `String` | Имя связи |

## Описание

Возвращает `CODE` связанной записи по имени связи.

> **Особенности:** Возвращает строковый CODE связанной записи по имени связи.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(GetLink_Link(JournalName, NewDoc.CODE, 'DOC1')); // CODE связанной записи
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`; `Материалы для документации/Скрипты/ScriptsJournal`

---

<a id="getlinks"></a>

# `GetLinks` — Получить список связей

## Синтаксис

```pascal
function GetLinks(Journal, Code: String; MaxRows: Integer): Variant
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Code` | `String` | CODE записи |
| `MaxRows` | `Integer` | Ограничение числа связей |

## Описание

Возвращает список связей записи.

> **Особенности:** Возвращает связи записи (`MaxRows` ограничивает выборку).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  DebugLog(_ToStr(GetLinks(JournalName, NewDoc.CODE, 100))); // список связей
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`

---

<a id="deletelinks"></a>

# `DeleteLinks` — Удаление связей

## Синтаксис

```pascal
procedure DeleteLinks(Journal, Code, Link: String)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Code` | `String` | CODE записи или пусто для обратных |
| `Link` | `String` | CODE связанной записи или пусто для всех исходящих |

## Описание

Удаляет связи записи журнала.

> **Особенности:** Удаляет связи записи **с** триггерами; семантика пустых Code/Link — как у `DeleteLinksNT`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // как DeleteLinksNT (ScriptsJournal), но с триггерами
  DeleteLinks(JournalName, NewDoc.CODE, '');
  DeleteLinks(JournalName, '', NewDoc.CODE);
end
```

</details>

_Источники сведений:_ `Материалы для документации/Скрипты/ScriptsJournal`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="undeletelinks"></a>

# `UnDeleteLinks` — Восстановление связей

## Синтаксис

```pascal
procedure UnDeleteLinks(Journal, Code, Link: String)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Code` | `String` | CODE записи |
| `Link` | `String` | CODE связанной записи |

## Описание

Восстанавливает ранее удалённые связи записи.

> **Особенности:** Восстанавливает удалённые связи записи (с триггерами).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  UnDeleteLinks(JournalName, NewDoc.CODE, ''); // восстановить связи записи
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`

---

<a id="deletelinksnt"></a>

# `DeleteLinksNT` — Удаление связей без запуска триггеров

## Синтаксис

```pascal
procedure DeleteLinksNT(Journal, Code, Link: String)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Code` | `String` | CODE записи; пустая строка — режим «все входящие на Link» |
| `Link` | `String` | CODE связанной записи; пустая строка — все исходящие с Code |

## Описание

Удаляет связи записи без запуска триггеров.

> **Особенности:** Удаление связей без триггеров. `DeleteLinksNT(J, CODE, '')` — все исходящие с записи; `DeleteLinksNT(J, '', CODE)` — все входящие на запись; оба аргумента заданы — одна пара.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // ScriptsJournal при пометке DELETED
  DeleteLinksNT(JournalName, NewDoc.CODE, ''); // все исходящие
  DeleteLinksNT(JournalName, '', NewDoc.CODE); // все входящие
end
```

</details>

_Источники сведений:_ `Материалы для документации/Скрипты/ScriptsJournal`

---

<a id="undeletelinksnt"></a>

# `UnDeleteLinksNT` — Восстановление связей без запуска триггеров

## Синтаксис

```pascal
procedure UnDeleteLinksNT(Journal, Code, Link: String)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Code` | `String` | CODE записи |
| `Link` | `String` | CODE связанной записи |

## Описание

Восстанавливает ранее удалённые связи без запуска триггеров.

> **Особенности:** Восстанавливает связи без запуска триггеров.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  UnDeleteLinksNT(JournalName, NewDoc.CODE, ''); // без триггеров
end
```

</details>

_Источники сведений:_ `Материалы для документации/source/fsCoreScript.pas`

---

<a id="asyncsetrecord"></a>

# `AsyncSetRecord` — Асинхронное сохранение записи

## Синтаксис

```pascal
procedure AsyncSetRecord(Journal: String; Doc: Variant)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Doc` | `Variant` | Документ для асинхронного сохранения с триггерами |

## Описание

Ставит сохранение записи журнала в очередь.

> **Особенности:** Ставит сохранение записи в очередь сообщений. Асинхронное сохранение **с** триггерами — чтобы уведомить связанные плагины (ScriptsJournal `SetSlaveDoc`).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // ScriptsJournal SetSlaveDoc — с триггерами (уведомить AutoScale)
  AsyncSetRecord(JournalName, _ObjEx([
    'CODE', Args.CODE, 'Doc_Link', LDocID, 'Doc_Numb', LSlaveDOCUMENT_NUMBER
  ]));
end
```

</details>

_Источники сведений:_ `Материалы для документации/Скрипты/ScriptsJournal`

---

<a id="asyncsetrecordnt"></a>

# `AsyncSetRecordNT` — Асинхронное сохранение без запуска триггеров

## Синтаксис

```pascal
procedure AsyncSetRecordNT(Journal: String; Doc: Variant)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Doc` | `Variant` | Документ для асинхронного сохранения без триггеров |

## Описание

Ставит сохранение записи без запуска триггеров в очередь.

> **Особенности:** Асинхронное сохранение без запуска триггеров. Асинхронное сохранение без триггеров — массовые правки пары отвесов без рекурсии.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  AsyncSetRecordNT(JournalName, _ObjEx([
    'CODE', LMasterLinkDoc.CODE, 'Doc_Link', LDocID, 'Doc_Numb', LSlaveDOCUMENT_NUMBER
  ]));
end
```

</details>

_Источники сведений:_ `Материалы для документации/Скрипты/ScriptsJournal`

---

<a id="asyncexecproc"></a>

# `AsyncExecProc` — Асинхронный вызов процедуры

## Синтаксис

```pascal
procedure AsyncExecProc(Journal, Name: String; Args: Variant)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Имя журнала |
| `Name` | `String` | Имя процедуры |
| `Args` | `Variant` | Аргументы процедуры (обычно `_ObjEx` / документ) |

## Описание

Ставит вызов хранимой процедуры журнала в очередь.

> **Особенности:** Ставит выполнение хранимой процедуры в очередь. Асинхронный вызов хранимой процедуры (не блокирует `OnAfterUpdate`).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // ScriptsJournal OnAfterUpdate — не блокировать сохранение
  if IsPackedGuid(NewDoc.RECORD_LINK) then
    AsyncExecProc(JournalName, 'UpdateWeighing2', NewDoc);
end
```

</details>

_Источники сведений:_ `Материалы для документации/Скрипты/ScriptsJournal`

---

<a id="asyncsetlink"></a>

# `AsyncSetLink` — Асинхронное создание связи

## Синтаксис

```pascal
procedure AsyncSetLink(Journal, Code, Name, Caption, LinkJournal, LinkType, Link: String)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Журнал исходной записи |
| `Code` | `String` | CODE исходной записи |
| `Name` | `String` | Имя связи |
| `Caption` | `String` | Отображаемое имя связи |
| `LinkJournal` | `String` | Журнал связанной записи |
| `LinkType` | `String` | Тип связи: SLAVE / MASTER / LINK |
| `Link` | `String` | CODE связанной записи |

## Описание

Ставит создание связи записей в очередь.

> **Особенности:** Ставит создание связи в очередь сообщений. Асинхронное создание связи с триггерами; аргументы как у `AsyncSetLinkNT`.

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  // как AsyncSetLinkNT (ScriptsJournal), но с триггерами
  AsyncSetLink(JournalName, Args.CODE, Args.NAME, Args.CAPTION,
    'DocsJournal', 'SLAVE', LDocID);
end
```

</details>

_Источники сведений:_ `Материалы для документации/Скрипты/ScriptsJournal`; `Материалы для документации/source/fsCoreScript.pas`

---

<a id="asyncsetlinknt"></a>

# `AsyncSetLinkNT` — Асинхронная связь без триггеров

## Синтаксис

```pascal
procedure AsyncSetLinkNT(Journal, Code, Name, Caption, LinkJournal, LinkType, Link: String)
```

## Параметры

| Параметр | Тип | Описание |
|:--|:--|:--|
| `Journal` | `String` | Журнал исходной записи |
| `Code` | `String` | CODE исходной записи |
| `Name` | `String` | Имя связи |
| `Caption` | `String` | Отображаемое имя связи |
| `LinkJournal` | `String` | Журнал связанной записи |
| `LinkType` | `String` | Тип связи: SLAVE / MASTER / LINK |
| `Link` | `String` | CODE связанной записи |

## Описание

Ставит создание связи без триггеров в очередь асинхронно.

> **Особенности:** Асинхронное создание связи без триггеров. Асинхронное создание связи без триггеров (`SetSlaveDoc`).

<details>
<summary><strong>Пример реализации</strong></summary>

```pascal
begin
  AsyncSetLinkNT(JournalName, Args.CODE, Args.NAME, Args.CAPTION,
    'DocsJournal', 'SLAVE', LDocID);
end
```

</details>

_Источники сведений:_ `Материалы для документации/Скрипты/ScriptsJournal`

---
