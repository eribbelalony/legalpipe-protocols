# INDEX.md — реестр модулей LegalPipe

Модулей: 11. Файлов в protocols/: 38 (14 файлов в корне protocols/ + 24 предыдущие ревизии в protocols/ПРЕДЫДУЩИЕ/).
sha_130 — SHA-256 локальной копии на узле 130; sha_GitHub — SHA-256 эталонного файла из ветки main.

| code | family | revision | sha_130 | sha_GitHub | inputs | outputs | called_by |
|---|---|---|---|---|---|---|---|
| LP-ORCH-001 | protocol_legalpipe | 67 | `88830ac0312e0e716cd5475542274392ac60b5bd2394f42988a9f3a48d5c3d87` | `9e79e141bd5faf5ec0f2d9141430721b806fc55b09340ade690927c33c83557c` | DOC.CARD | META.MANIFEST(G0), META.LOG(G3), DOC.KOMPLEKT(G5) | основатель |
| LP-PROT-INPUT | protokol_INPUT | 327 | `905a1c6fc2b82081d9988a323bbb92338ffa7f9805d3e0b6e0e22cc7db67a15b` | `905a1c6fc2b82081d9988a323bbb92338ffa7f9805d3e0b6e0e22cc7db67a15b` | DOC.RAW | DOC.SINGLE(G0) | protocol_legalpipe@S0 |
| LP-PROT-DOVODY2 | protokol_DOVODY2 | 34 | `PENDING_130_SYNC` | `329490b205fa94d9f2f6dd2590ff08451a27f94ae5985eada39904f808a00731` | REG.TEZISY, REG.UMOLCH, DOC.VOPROSY | REG.DOVODY(G2) | protocol_legalpipe@S2 |
| LP-PROT-VOPROSY | protokol_VOPROSY_AS_DOKAZATELSTVO | 212 | `PENDING_130_SYNC` | `d3604d3f5f105e96e8f187262bc3f90ba55c31af37c278a8f82f018f6c88eb31` | REG.DOVODY, REG.TEZISY, REG.UMOLCH, REG.ISKAZH | DOC.PAIR(G3) | protocol_legalpipe@S3 |
| LP-PROT-PROVERKA | protokol_проверка_вопросов | 19 | `1e63b090afddfeecf14b9e696b49e54d5ac6c2188a9837f45ca5a8e9ecf04ade` | `1e63b090afddfeecf14b9e696b49e54d5ac6c2188a9837f45ca5a8e9ecf04ade` | DOC.PAIR | DOC.CHECK(G3) | protocol_legalpipe@S3 |
| LP-PROT-TEZISY | протокол_ТЕЗИСЫ | 36 | `fce35d399baf39df91371bca3c3ea8b0146e0aea6f0e2745e3e6825965f02479` | `fce35d399baf39df91371bca3c3ea8b0146e0aea6f0e2745e3e6825965f02479` | DOC.SINGLE | REG.TEZISY(G1) | protocol_legalpipe@S1 |
| LP-PROT-UMOLCH | протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ | 128 | `PENDING_130_SYNC` | `48e74d3ce7415f382b0f402e941b4e0ef5552fcde1c9613a2588fde26f321046` | DOC.SINGLE | REG.UMOLCH(G1), REG.ISKAZH(G1) | protocol_legalpipe@S1 |
| LP-PROT-VOPROSY-STORONY | протокол_ВОПРОСЫ_СТОРОНЫ | 27 | `7bebfe9d4722f57dc66b3729768e647548d7109ecf266571328715238aeaa671` | `7bebfe9d4722f57dc66b3729768e647548d7109ecf266571328715238aeaa671` | REG.TEZISY, REG.UMOLCH | DOC.VOPROSY(G2) | protocol_legalpipe@S2 |
| LP-STD-REPORT | протокол_полного_ответа | 02 | `f5fba1edc945cfd56d208c4176104045b8a53dfac24dacdde9bede721d76b5d5` | `997a59ed6e8b9003fb1b6132c3301fa948429a73a887e7da596f2a537f3648f2` | DOC.KOMPLEKT | META.LOG(G7) | protocol_legalpipe@G7 |
| LP-STD-CARD | start_data.template | 16 | `28da044bdd404f9f01e7949b9e20389d2778b00196ee5a0cdfbc4d31263f9f37` | `28da044bdd404f9f01e7949b9e20389d2778b00196ee5a0cdfbc4d31263f9f37` | — | DOC.CARD(G0) | внешний |
| LP-PROT-CHG | protokol_о_внесении_изменений_в_протоколы | 34 | `PENDING_130_SYNC` | `a87e2b9fb55e18cc7c433f31cc2aa2ad2e11de5f04c13215f95ee641de4da8c4` | — | — | внешний |

## Внешние зависимости

| файл | sha_130 | sha_GitHub | примечание |
|---|---|---|---|
| протокол_верстки_pdf_standart_46.md | `2517331a99c23acea14efaba6d918b59a7e6c9312e13bfa69757d08c6e850744` | `2517331a99c23acea14efaba6d918b59a7e6c9312e13bfa69757d08c6e850744` | без YAML-контракта; производитель REPR.PDF; вне набора 11 |


Примечание по синхронизации: SHA-256 GitHub вычислен по опубликованным UTF-8 байтам для новых ревизий CHG 32, DOVODY2 34, VOPROSY 212 и UMOLCH 128. Значения sha_130, сохранённые до миграции, являются последними известными контрольными суммами и НЕ подтверждают текущее состояние узла 130. Новые ревизии имеют PENDING_130_SYNC. Hermes обязан заново вычислить SHA-256 всех файлов на узле 130; PENDING или старое значение не является PASS.


## Корпоративное управление разработкой (не входит в число продуктовых модулей)

| code | family | revision | canonical file |
|---|---|---|---|
| LP-DEV-ORCH-001 | protocol_legalpipe_development_orchestrator | 05 | [protocol_legalpipe_development_orchestrator_05.md](protocols/protocol_legalpipe_development_orchestrator_05.md) |
| LP-EXCHANGE-001 | протокол_обмена_файлами | 04 | [протокол_обмена_файлами_04.md](protocols/протокол_обмена_файлами_04.md) |
