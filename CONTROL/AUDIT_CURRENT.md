# LegalPipe — Current Audit Control

> Постоянная точка управления для Qwen. Читай весь файл при каждом обращении. Не используй сохранённые старые копии.

## Control metadata

- Document: `CONTROL/AUDIT_CURRENT.md`
- Status: `APPROVED_FOR_EXECUTION`
- Audit cycle: `LP-AUDIT-20261230-002`
- Sync task: `LP-SYNC-20261230-001`
- Updated: 2026-12-30
- Canonical corporate source of truth: GitHub `eribbelalony/legalpipe-protocols`, branch `main`.
- Private task/report bridge: `eribbelalony/legalpipe-agent-bridge`, branch `main`.
- Client/case materials: remain outside GitHub in designated local storage. Never copy or publish them here.

## Owner authorization — explicit

Владелец прямо уполномочил ChatGPT:
- самостоятельно проводить аудит LegalPipe;
- непосредственно исправлять необходимые корпоративные файлы в GitHub;
- сообщать Qwen о проведённом аудите и опубликованных исправлениях;
- ставить Qwen перед фактом готового эталона;
- поручать Qwen передать Hermes задание на приведение узла 130 к GitHub-эталону.

Qwen — диспетчер. Hermes — исполнитель синхронизации. Hermes не должен самостоятельно переписывать нормативное содержимое и не должен публиковать альтернативные редакции на узле 130.

**Текущий статус APPROVED_FOR_EXECUTION разрешает только конкретную операцию LP-SYNC-20261230-001, описанную ниже.** Это не разрешение Hermes самостоятельно изменять GitHub или проектировать корпоративные правила.

## Audit result and changes already published

Первое задание `LP-AUDIT-20261230-001` не имеет опубликованного отчёта в `REPORTS_HERMES/`. Его исполнение не подтверждено и оно не принимается как завершённое. ChatGPT провёл повторный аудит непосредственно по GitHub и самостоятельно опубликовал следующие исправления.

### GitHub baseline

- Protocol repository HEAD before this control update: `3b2c1bec054783f8cb95442f960212a5b2e8a75a`.
- Private bridge HEAD after publishing the sync task: `04e7d9cae755d0ba7d946cb142b26b8f834915c4`.
- При исполнении Hermes обязан повторно получить свежий HEAD ветки main. Не полагаться на указанные SHA как на текущие после публикации этого контрольного файла.

### Changes published by ChatGPT

- `protocols/protokol_о_внесении_изменений_в_протоколы_32.md` — LP-PROT-CHG-001 rev.32: GitHub canonical, обязательный снимок, запрет удаления, сохранение локальных-only файлов, SHA-256, атомарная замена и TUI.
- `RULES.md`, `README.md`, `LANGUAGE.md`, `lang/call.md` — согласованы с GitHub-as-source-of-truth.
- `protocols/protokol_VOPROSY_AS_DOKAZATELSTVO_212.md` — объявлены фактически используемые входы REG.UMOLCH и REG.ISKAZH; активные ссылки приведены к INPUT 327 и ТЕЗИСЫ 36.
- `protocols/protokol_DOVODY2_34.md` — активные ссылки приведены к INPUT 327 и ТЕЗИСЫ 36.
- `protocols/протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ_128.md` — действующие разделы очищены от отменённого контура PLUS и лимита 45; ссылки текущего паспорта приведены к INPUT 327 и ТЕЗИСЫ 36. Исторические записи сохранены.
- `lang/types.md`, `LANGUAGE.md` — потребители REG.UMOLCH и REG.ISKAZH согласованы с контрактом VOPROSY 212.
- `INDEX.md` — обновлены family-max и SHA-256 GitHub; SHA-256 узла 130 для новых ревизий оставлены PENDING до проверки Hermes.
- `LINK_REPORT.md` — прежний PASS помечен как не подтверждённый для текущего HEAD. Требуется воспроизводимый запуск линкера.

Intermediate files `DOVODY2_31/32/33`, `VOPROSY_209/210/211`, `CHG_30/31` и `УМОЛЧАНИЯ_126/127` сохранены в GitHub как предыдущие ревизии. Они не являются family-max и не должны заменять текущие версии из INDEX.

### Verified issues

1. В старом `LP-PROT-CHG-001` rev.29 узел 130 был указан как источник истины. Новая rev.32 устанавливает GitHub как эталон и закрепляет безопасную синхронизацию.
2. В VOPROSY rev.208 раздел 8.5 использовал реестры умолчаний и искажений, но YAML-контракт не объявлял REG.UMOLCH и REG.ISKAZH. Rev.212 исправляет интерфейс.
3. В DOVODY2 rev.30 действующий текст ссылался на INPUT 326 и ТЕЗИСЫ 35. Rev.34 обновляет активные ссылки.
4. В УМОЛЧАНИЯ rev.125 действующие разделы содержали отменённый PLUS и лимит 45 файлов. Rev.128 исправляет активные разделы, сохраняя историю.
5. Старый LINK_REPORT заявлял PASS, но скрипт линкера отсутствует в GitHub и текущая схема не прошла повторный запуск. G4 остаётся NOT VERIFIED.
6. Текущие значения sha_130 в INDEX — исторические, а не подтверждение состояния узла 130. Все должны быть пересчитаны Hermes.

Не всё проверено: ChatGPT не имеет прямого доступа к файловой системе узла 130. Не утверждай, что узел 130 уже синхронизирован.

## Approved task for Qwen → Hermes

**Task ID:** `LP-SYNC-20261230-001`  
**Status:** `READY_FOR_EXECUTION`  
**Scope:** safe synchronization of corporate protocols from GitHub main to node 130.

Qwen должен передать Hermes следующие обязательные инструкции:

1. Получить актуальный HEAD `eribbelalony/legalpipe-protocols/main` и использовать GitHub как единственный эталон.
2. Установить фактический путь корпоративного каталога на узле 130. Ожидаемый путь: `/srv/docs/LEGALPIPE/protocols/`; если отличается — зафиксировать фактический путь, не угадывать.
3. До любых изменений провести полный инвентарь файлов и подкаталогов на 130: относительный путь, размер, время изменения, SHA-256. Отдельно выявить совпадающие, отличающиеся, GitHub-only и local-only файлы.
4. До первой замены создать полный проверяемый снимок целевого каталога вне него самого. Проверить полноту, читаемость, число файлов и SHA-256. Если снимок не прошёл проверку — остановиться.
5. Синхронизировать все корпоративные файлы из GitHub tree, сохраняя относительные пути и точные байты. Особое внимание текущим family-max:
   - `protocol_legalpipe_67.md`
   - `protokol_DOVODY2_34.md`
   - `protokol_INPUT_327.md`
   - `protokol_VOPROSY_AS_DOKAZATELSTVO_212.md`
   - `protokol_о_внесении_изменений_в_протоколы_30.md`
   - `protokol_проверка_вопросов_19.md`
   - `start_data.template.md`
   - `протокол_ВОПРОСЫ_СТОРОНЫ_27.md`
   - `протокол_ТЕЗИСЫ_36.md`
   - `протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ_128.md`
   - `протокол_верстки_pdf_standart_46.md`
   - `протокол_полного_ответа_02.md`
6. Не удалять файлы. Не использовать `rsync --delete`. Все local-only файлы оставить на месте и отметить `LOCAL_ONLY_REVIEW`. Не перемещать старые версии в `ПРЕДЫДУЩИЕ/` без отдельной классификации.
7. При конфликте сначала сохранить локальный файл в проверенном снимке. Только после этого разрешена замена рабочей копии байтами GitHub. Для каждого файла использовать временный файл, SHA-256 до атомарной замены и повторный SHA-256 после неё.
8. Не затрагивать клиентские дела, первичные документы, доказательства, ПДн, секреты и любые пути вне корпоративного протокольного слоя.
9. Если на узле 130 существуют копии `INDEX.md`, `LANGUAGE.md`, `lang/`, `RULES.md` и `README.md` в установленном корпоративном расположении, сравнить и синхронизировать их теми же безопасными правилами. Не создавать неизвестные пути.
10. В TUI вывести полный текст текущих новых/изменённых family-max протоколов CHG 32, DOVODY2 34, VOPROSY 212 и УМОЛЧАНИЯ 128, с GitHub URL и SHA-256. Большие файлы выводить последовательными пронумерованными фрагментами до полного завершения. Обнаруженные новые протоколы, вручную опубликованные владельцем, также вывести полностью.
11. Опубликовать отчёт в приватном bridge: `REPORTS_HERMES/LP-SYNC-20261230-001_REPORT.md`. В отчёте указать свежий HEAD, фактический путь 130, инвентарь до/после, путь и SHA-256 снимка, файлы добавленные/заменённые/совпавшие/local-only, SHA-256 GitHub и 130, команды, тесты, TUI-файлы и блокировки.
12. Не редактировать GitHub. Не менять нормативный текст. После отчёта остановиться.

**Критерий завершения:** каждый обязательный файл совпадает с GitHub по SHA-256; снимок проверен; все local-only файлы сохранены; удаления не выполнялись; клиентские данные не затронуты. Иначе статус BLOCKED с точной причиной. Не заявлять PASS без доказательств.

Private task record: `TASKS_HERMES/LP-SYNC-20261230-001.md` in `legalpipe-agent-bridge`.

## Instructions for Qwen

1. Read the complete current contents of this file on every invocation.
2. Tell the owner that ChatGPT has audited and directly updated the GitHub canonical files listed above.
3. Relay task `LP-SYNC-20261230-001` to Hermes using the exact instructions in this public control file. Do not rewrite or weaken the no-loss requirements.
4. Hermes must treat GitHub main as the exact target and node 130 as the copy to reconcile.
5. Require full TUI output for the four current family-max protocols and any newly discovered owner-uploaded protocol.
6. Qwen must not edit GitHub, invent protocol changes, or authorize Hermes to delete or move local-only files.
7. No additional owner approval is required for this specific synchronization task; the owner has explicitly authorized it.

## Security

Never copy or publish client files, personal data, evidence, credentials, API keys, tokens, secrets, or private case content. Keep execution metadata safe and non-sensitive.


## New archive policy and synchronization task — 2026-12-30

ChatGPT has published LP-PROT-CHG-001 rev.34. The current canonical file is:
`protocols/protokol_о_внесении_изменений_в_протоколы_34.md`

The new revision makes GitHub archival mandatory:
- only family-max remains in the root of `protocols/`;
- all previous numbered revisions and their unambiguously associated sidecars belong in `protocols/ПРЕДЫДУЩИЕ/`;
- archival is part of the same Git commit as publication of a new revision;
- moves preserve the exact blob/content; no deletion or overwriting;
- the initial migration of existing GitHub history must be audited and verified;
- INDEX and links must be updated;
- Hermes must reread rev.34 and synchronize node 130 to the new exact GitHub tree.

**New task for Qwen → Hermes:** `LP-ARCHIVE-SYNC-20261230-002`

Qwen must tell Hermes:
1. Read the entire current LP-PROT-CHG-001 rev.34 from GitHub main, not a local or cached copy.
2. Update the protocol layer on node 130 to match GitHub, including the new `protocols/ПРЕДЫДУЩИЕ/` structure. Do not touch client/case materials.
3. Before any node-130 changes, inventory the complete protocol tree, create and verify an immutable backup outside the target tree, and preserve every local-only file. No deletion, no `rsync --delete`.
4. Detect and report any local paths that differ from GitHub. Do not overwrite or move local-only files. Conflicts must be backed up and checksummed before replacement.
5. Apply the exact GitHub paths and bytes, including archived previous revisions. Verify SHA-256 for every protocol and sidecar.
6. Print the complete text of rev.34 in TUI, in numbered chunks if needed, with its GitHub URL and SHA-256. Also print any other newly changed protocols in full.
7. Publish a report to the private bridge under `REPORTS_HERMES/LP-ARCHIVE-SYNC-20261230-002_REPORT.md`, with before/after inventories, backup path and checksum, changed paths, local-only files, SHA-256 results, and blockers.
8. Do not edit GitHub or normative text. Stop and report if mapping, backup, or conflict handling is uncertain.

Status: `READY_FOR_EXECUTION`. This is a synchronization instruction only, not permission for Hermes to change the GitHub canonical source.


Correction: LP-PROT-CHG-001 rev.34 supersedes rev.33 and removes the remaining obsolete step-5 instruction to derive family-max from node 130. The only authority is GitHub main. Hermes must read rev.34, not rev.33.
