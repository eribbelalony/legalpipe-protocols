# INDEX.md — реестр модулей LegalPipe

Модулей: 11. Файлов в protocols/: 12 (11 модулей + 1 внешняя зависимость).
sha_публичная — фактический sha256 опубликованных байтов (raw GitHub).

| code | family | revision | sha_канон | sha_публичная | inputs | outputs | called_by |
|---|---|---|---|---|---|---|---|
| LP-ORCH-001 | protocol_legalpipe | 67 |  |  | DOC.CARD | META.MANIFEST(G0), META.LOG(G3), DOC.KOMPLEKT(G5) | основатель |
| LP-PROT-INPUT | protokol_INPUT | 327 |  |  | DOC.RAW | DOC.SINGLE(G0) | protocol_legalpipe@S0 |
| LP-PROT-DOVODY2 | protokol_DOVODY2 | 30 |  |  | REG.TEZISY, REG.UMOLCH, DOC.VOPROSY | REG.DOVODY(G2) | protocol_legalpipe@S2 |
| LP-PROT-VOPROSY | protokol_VOPROSY_AS_DOKAZATELSTVO | 208 |  |  | REG.DOVODY, REG.TEZISY | DOC.PAIR(G3) | protocol_legalpipe@S3 |
| LP-PROT-PROVERKA | protokol_проверка_вопросов | 19 |  |  | DOC.PAIR | DOC.CHECK(G3) | protocol_legalpipe@S3 |
| LP-PROT-TEZISY | протокол_ТЕЗИСЫ | 36 |  |  | DOC.SINGLE | REG.TEZISY(G1) | protocol_legalpipe@S1 |
| LP-PROT-UMOLCH | протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ | 125 |  |  | DOC.SINGLE | REG.UMOLCH(G1), REG.ISKAZH(G1) | protocol_legalpipe@S1 |
| LP-PROT-VOPROSY-STORONY | протокол_ВОПРОСЫ_СТОРОНЫ | 27 |  |  | REG.TEZISY, REG.UMOLCH | DOC.VOPROSY(G2) | protocol_legalpipe@S2 |
| LP-STD-REPORT | протокол_полного_ответа | 02 |  |  | DOC.KOMPLEKT | META.LOG(G7) | protocol_legalpipe@G7 |
| LP-STD-CARD | start_data.template | 16 |  |  | — | DOC.CARD(G0) | внешний |
| LP-PROT-CHG | protokol_о_внесении_изменений_в_протоколы | 29 |  |  | — | — | внешний |

## Внешние зависимости

| файл | sha_канон | sha_публичная | примечание |
|---|---|---|---|
| протокол_верстки_pdf_standart_46.md |  |  | без YAML-контракта; производитель REPR.PDF; вне набора 11 |

## Внешние зависимости

| файл | sha_канон | sha_публичная | примечание |
|---|---|---|---|
| протокол_верстки_pdf_standart_46.md |  |  | без YAML-контракта; производитель REPR.PDF; вне набора 11 |
