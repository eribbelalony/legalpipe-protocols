# INDEX.md — реестр модулей LegalPipe

Модулей: 11. Файлов в protocols/: 19 (11 текущих модулей + 1 внешняя зависимость + 7 сохранённых предыдущих ревизий).
sha_130 — SHA-256 локальной копии на узле 130; sha_GitHub — SHA-256 эталонного файла из ветки main.

| code | family | revision | sha_130 | sha_GitHub | inputs | outputs | called_by |
|---|---|---|---|---|---|---|---|
| LP-ORCH-001 | protocol_legalpipe | 67 | `88830ac0312e0e716cd5475542274392ac60b5bd2394f42988a9f3a48d5c3d87` | `9e79e141bd5faf5ec0f2d9141430721b806fc55b09340ade690927c33c83557c` | DOC.CARD | META.MANIFEST(G0), META.LOG(G3), DOC.KOMPLEKT(G5) | основатель |
| LP-PROT-INPUT | protokol_INPUT | 327 | `905a1c6fc2b82081d9988a323bbb92338ffa7f9805d3e0b6e0e22cc7db67a15b` | `905a1c6fc2b82081d9988a323bbb92338ffa7f9805d3e0b6e0e22cc7db67a15b` | DOC.RAW | DOC.SINGLE(G0) | protocol_legalpipe@S0 |
| LP-PROT-DOVODY2 | protokol_DOVODY2 | 32 | `PENDING_130_SYNC` | `109fe421a5797ff15e93483e300012fa422c4511190d0cc9d68b60f38b63aeab` | REG.TEZISY, REG.UMOLCH, DOC.VOPROSY | REG.DOVODY(G2) | protocol_legalpipe@S2 |
| LP-PROT-VOPROSY | protokol_VOPROSY_AS_DOKAZATELSTVO | 210 | `PENDING_130_SYNC` | `c93853855a00a9b28225c3f5ec97d6aa3e3d6d60e11b81712157ef3cf7211c61` | REG.DOVODY, REG.TEZISY, REG.UMOLCH, REG.ISKAZH | DOC.PAIR(G3) | protocol_legalpipe@S3 |
| LP-PROT-PROVERKA | protokol_проверка_вопросов | 19 | `1e63b090afddfeecf14b9e696b49e54d5ac6c2188a9837f45ca5a8e9ecf04ade` | `1e63b090afddfeecf14b9e696b49e54d5ac6c2188a9837f45ca5a8e9ecf04ade` | DOC.PAIR | DOC.CHECK(G3) | protocol_legalpipe@S3 |
| LP-PROT-TEZISY | протокол_ТЕЗИСЫ | 36 | `fce35d399baf39df91371bca3c3ea8b0146e0aea6f0e2745e3e6825965f02479` | `fce35d399baf39df91371bca3c3ea8b0146e0aea6f0e2745e3e6825965f02479` | DOC.SINGLE | REG.TEZISY(G1) | protocol_legalpipe@S1 |
| LP-PROT-UMOLCH | протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ | 127 | `PENDING_130_SYNC` | `2166c86ecd644f069c0d42d3152fb59c4a064743d83cc0fdf94aca5fba2355cf` | DOC.SINGLE | REG.UMOLCH(G1), REG.ISKAZH(G1) | protocol_legalpipe@S1 |
| LP-PROT-VOPROSY-STORONY | протокол_ВОПРОСЫ_СТОРОНЫ | 27 | `7bebfe9d4722f57dc66b3729768e647548d7109ecf266571328715238aeaa671` | `7bebfe9d4722f57dc66b3729768e647548d7109ecf266571328715238aeaa671` | REG.TEZISY, REG.UMOLCH | DOC.VOPROSY(G2) | protocol_legalpipe@S2 |
| LP-STD-REPORT | протокол_полного_ответа | 02 | `f5fba1edc945cfd56d208c4176104045b8a53dfac24dacdde9bede721d76b5d5` | `997a59ed6e8b9003fb1b6132c3301fa948429a73a887e7da596f2a537f3648f2` | DOC.KOMPLEKT | META.LOG(G7) | protocol_legalpipe@G7 |
| LP-STD-CARD | start_data.template | 16 | `28da044bdd404f9f01e7949b9e20389d2778b00196ee5a0cdfbc4d31263f9f37` | `28da044bdd404f9f01e7949b9e20389d2778b00196ee5a0cdfbc4d31263f9f37` | — | DOC.CARD(G0) | внешний |
| LP-PROT-CHG | protokol_о_внесении_изменений_в_протоколы | 30 | `PENDING_130_SYNC` | `78576a4854f2bc1f36aa4768371cafa73519c4ed307a9b08c15203a27eab78ea` | — | — | внешний |

## Внешние зависимости

| файл | sha_130 | sha_GitHub | примечание |
|---|---|---|---|
| протокол_верстки_pdf_standart_46.md | `2517331a99c23acea14efaba6d918b59a7e6c9312e13bfa69757d08c6e850744` | `2517331a99c23acea14efaba6d918b59a7e6c9312e13bfa69757d08c6e850744` | без YAML-контракта; производитель REPR.PDF; вне набора 11 |


Примечание по синхронизации: SHA-256 GitHub вычислен по опубликованным UTF-8 байтам для новых ревизий CHG 30, DOVODY2 32, VOPROSY 210 и UMOLCH 127. Значения sha_130, сохранённые до миграции, являются последними известными контрольными суммами и НЕ подтверждают текущее состояние узла 130. Новые ревизии имеют PENDING_130_SYNC. Hermes обязан заново вычислить SHA-256 всех файлов на узле 130; PENDING или старое значение не является PASS.
