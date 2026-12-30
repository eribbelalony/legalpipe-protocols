# INDEX.md — реестр модулей LegalPipe

Модулей: 11. Файлов в protocols/: 12 (11 модулей + 1 внешняя зависимость).
sha_публичная — фактический sha256 опубликованных байтов (raw GitHub).

| code | family | revision | sha_канон | sha_публичная | inputs | outputs | called_by |
|---|---|---|---|---|---|---|---|
| LP-ORCH-001 | protocol_legalpipe | 67 | `88830ac0312e0e716cd5475542274392ac60b5bd2394f42988a9f3a48d5c3d87` | `9e79e141bd5faf5ec0f2d9141430721b806fc55b09340ade690927c33c83557c` | DOC.CARD | META.MANIFEST(G0), META.LOG(G3), DOC.KOMPLEKT(G5) | основатель |
| LP-PROT-INPUT | protokol_INPUT | 327 | `905a1c6fc2b82081d9988a323bbb92338ffa7f9805d3e0b6e0e22cc7db67a15b` | `905a1c6fc2b82081d9988a323bbb92338ffa7f9805d3e0b6e0e22cc7db67a15b` | DOC.RAW | DOC.SINGLE(G0) | protocol_legalpipe@S0 |
| LP-PROT-DOVODY2 | protokol_DOVODY2 | 30 | `e163540ccd16f33526b427e7bf5bbe15a96d30c473ff64a086dbf8e8e97972d7` | `e163540ccd16f33526b427e7bf5bbe15a96d30c473ff64a086dbf8e8e97972d7` | REG.TEZISY, REG.UMOLCH, DOC.VOPROSY | REG.DOVODY(G2) | protocol_legalpipe@S2 |
| LP-PROT-VOPROSY | protokol_VOPROSY_AS_DOKAZATELSTVO | 208 | `9fa4566376a4ec2f178fa0ff61ebbaac65c27f8c5ecfc58df4394fcde1d7294f` | `9fa4566376a4ec2f178fa0ff61ebbaac65c27f8c5ecfc58df4394fcde1d7294f` | REG.DOVODY, REG.TEZISY | DOC.PAIR(G3) | protocol_legalpipe@S3 |
| LP-PROT-PROVERKA | protokol_проверка_вопросов | 19 | `1e63b090afddfeecf14b9e696b49e54d5ac6c2188a9837f45ca5a8e9ecf04ade` | `1e63b090afddfeecf14b9e696b49e54d5ac6c2188a9837f45ca5a8e9ecf04ade` | DOC.PAIR | DOC.CHECK(G3) | protocol_legalpipe@S3 |
| LP-PROT-TEZISY | протокол_ТЕЗИСЫ | 36 | `fce35d399baf39df91371bca3c3ea8b0146e0aea6f0e2745e3e6825965f02479` | `fce35d399baf39df91371bca3c3ea8b0146e0aea6f0e2745e3e6825965f02479` | DOC.SINGLE | REG.TEZISY(G1) | protocol_legalpipe@S1 |
| LP-PROT-UMOLCH | протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ | 125 | `MISSING` | `d5558cd419c8d46bdc958064cb97f963d1ea793866414c025906ec15033512ed` | DOC.SINGLE | REG.UMOLCH(G1), REG.ISKAZH(G1) | protocol_legalpipe@S1 |
| LP-PROT-VOPROSY-STORONY | протокол_ВОПРОСЫ_СТОРОНЫ | 27 | `MISSING` | `d5558cd419c8d46bdc958064cb97f963d1ea793866414c025906ec15033512ed` | REG.TEZISY, REG.UMOLCH | DOC.VOPROSY(G2) | protocol_legalpipe@S2 |
| LP-STD-REPORT | протокол_полного_ответа | 02 | `MISSING` | `d5558cd419c8d46bdc958064cb97f963d1ea793866414c025906ec15033512ed` | DOC.KOMPLEKT | META.LOG(G7) | protocol_legalpipe@G7 |
| LP-STD-CARD | start_data.template | 16 | `28da044bdd404f9f01e7949b9e20389d2778b00196ee5a0cdfbc4d31263f9f37` | `28da044bdd404f9f01e7949b9e20389d2778b00196ee5a0cdfbc4d31263f9f37` | — | DOC.CARD(G0) | внешний |
| LP-PROT-CHG | protokol_о_внесении_изменений_в_протоколы | 29 | `441b7e67aa4cd8dbce2fd405a65e2971b9fab8563542aa0564c674b8a7a85d07` | `c06ba80d58de06bafe13e103fa44dc9c793207d169dddf18ee80cb3822503326` | — | — | внешний |

## Внешние зависимости

| файл | sha_канон | sha_публичная | примечание |
|---|---|---|---|
| протокол_верстки_pdf_standart_46.md |  |  | без YAML-контракта; производитель REPR.PDF; вне набора 11 |

## Внешние зависимости

| файл | sha_канон | sha_публичная | примечание |
|---|---|---|---|
| протокол_верстки_pdf_standart_46.md |  |  | без YAML-контракта; производитель REPR.PDF; вне набора 11 |

## Внешние зависимости

| файл | sha_канон | sha_публичная | примечание |
|---|---|---|---|
| протокол_верстки_pdf_standart_46.md |  |  | без YAML-контракта; производитель REPR.PDF; вне набора 11 |

## Внешние зависимости

| файл | sha_канон | sha_публичная | примечание |
|---|---|---|---|
| протокол_верстки_pdf_standart_46.md | `2517331a99c23acea14efaba6d918b59a7e6c9312e13bfa69757d08c6e850744` | `2517331a99c23acea14efaba6d918b59a7e6c9312e13bfa69757d08c6e850744` | без YAML-контракта; производитель REPR.PDF; вне набора 11 |
