# INDEX.md — реестр модулей LegalPipe

Модулей: 11. sha_канон — фактический sha256 файла /tmp/t43/new/.
sha_публичная — PENDING (будет вычислен при обезличивании для GitHub, задание №48c).

| code | family | revision | sha_канон | sha_публичная | inputs | outputs | called_by |
|---|---|---|---|---|---|---|---|
| LP-ORCH-001 | protocol_legalpipe | 67 | `640172ed9f4fd8311eca5fe874e2a190921c911e19238ebdde2664ded0798f08` | PENDING | DOC.CARD | META.MANIFEST(G0), META.LOG(G3), DOC.KOMPLEKT(G5) | основатель |
| LP-PROT-INPUT | protokol_INPUT | 327 | `5825832a0a829c66e8845eb290966f9c2151914bd69d84ab3e01fe72d2d61a2d` | PENDING | DOC.RAW | DOC.SINGLE(G0) | protocol_legalpipe@S0 |
| LP-PROT-DOVODY2 | protokol_DOVODY2 | 30 | `30a9d366104a17583231b613b5918b923b0da94931d17ea3f46264431ece07cd` | PENDING | REG.TEZISY, REG.UMOLCH, DOC.VOPROSY | REG.DOVODY(G2) | protocol_legalpipe@S2 |
| LP-PROT-VOPROSY | protokol_VOPROSY_AS_DOKAZATELSTVO | 208 | `1f03467ce63cdf968db2486d3b4114ae35c1378d7fa2d84c6ca4d5a26448ce48` | PENDING | REG.DOVODY, REG.TEZISY | DOC.PAIR(G3) | protocol_legalpipe@S3 |
| LP-PROT-PROVERKA | protokol_проверка_вопросов | 19 | `d8ea7276d2ab7b96fda5c691ce785292edf018d09066486650fa1b4b7b1240ea` | PENDING | DOC.PAIR | DOC.CHECK(G3) | protocol_legalpipe@S3 |
| LP-PROT-TEZISY | протокол_ТЕЗИСЫ | 36 | `62c34217ae2df8d2b89ac1e4d5f1f3c7a0eceb927839f521a6ef9581df45334e` | PENDING | DOC.SINGLE | REG.TEZISY(G1) | protocol_legalpipe@S1 |
| LP-PROT-UMOLCH | протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ | 125 | `9a04e10b9629f1cee78b2b34861c8e718d82e4f1208dd0bac5ba8836e5f9c196` | PENDING | DOC.SINGLE | REG.UMOLCH(G1), REG.ISKAZH(G1) | protocol_legalpipe@S1 |
| LP-PROT-VOPROSY-STORONY | протокол_ВОПРОСЫ_СТОРОНЫ | 27 | `b45c8d2eabf66d37bdf293ae1c69656e1d58220dccffc6b76a7efb17d14b6473` | PENDING | REG.TEZISY, REG.UMOLCH | DOC.VOPROSY(G2) | protocol_legalpipe@S2 |
| LP-STD-REPORT | протокол_полного_ответа | 02 | `f5fba1edc945cfd56d208c4176104045b8a53dfac24dacdde9bede721d76b5d5` | PENDING | DOC.KOMPLEKT | META.LOG(G7) | protocol_legalpipe@G7 |
| LP-STD-CARD | start_data.template | 16 | `28da044bdd404f9f01e7949b9e20389d2778b00196ee5a0cdfbc4d31263f9f37` | PENDING | — | DOC.CARD(G0) | внешний |
| LP-PROT-CHG | protokol_о_внесении_изменений_в_протоколы | 29 | `441b7e67aa4cd8dbce2fd405a65e2971b9fab8563542aa0564c674b8a7a85d07` | PENDING | — | — | внешний |
