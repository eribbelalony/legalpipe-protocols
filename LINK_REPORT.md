# LINK_REPORT.md — результат проверки перетекания

Модулей проверено: 11. Стыков: 13.

## Таблица стыков

| Модуль-производитель | Выходной тип | → Модуль-потребитель | Входной тип | Стык |
|---|---|---|---|---|
| protocol_legalpipe | DOC.KOMPLEKT | → протокол_полного_ответа | DOC.KOMPLEKT | СТЫК ОК (producer-declared) |
| protokol_DOVODY2 | REG.DOVODY | → protokol_VOPROSY_AS_DOKAZATELSTVO | REG.DOVODY | СТЫК ОК (producer-declared) |
| protokol_INPUT | DOC.SINGLE | → протокол_ТЕЗИСЫ | DOC.SINGLE | СТЫК ОК (producer-declared) |
| protokol_INPUT | DOC.SINGLE | → протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ | DOC.SINGLE | СТЫК ОК (producer-declared) |
| protokol_VOPROSY_AS_DOKAZATELSTVO | DOC.PAIR | → protokol_проверка_вопросов | DOC.PAIR | СТЫК ОК (producer-declared) |
| start_data.template | DOC.CARD | → protocol_legalpipe | DOC.CARD | СТЫК ОК (producer-declared) |
| ВНЕШНИЙ | DOC.RAW | → protokol_INPUT | DOC.RAW | СТЫК ОК (external) |
| протокол_ВОПРОСЫ_СТОРОНЫ | DOC.VOPROSY | → protokol_DOVODY2 | DOC.VOPROSY | СТЫК ОК (producer-declared) |
| протокол_ТЕЗИСЫ | REG.TEZISY | → protokol_DOVODY2 | REG.TEZISY | СТЫК ОК (producer-declared) |
| протокол_ТЕЗИСЫ | REG.TEZISY | → protokol_VOPROSY_AS_DOKAZATELSTVO | REG.TEZISY | СТЫК ОК (producer-declared) |
| протокол_ТЕЗИСЫ | REG.TEZISY | → протокол_ВОПРОСЫ_СТОРОНЫ | REG.TEZISY | СТЫК ОК (producer-declared) |
| протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ | REG.UMOLCH | → protokol_DOVODY2 | REG.UMOLCH | СТЫК ОК (producer-declared) |
| протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ | REG.UMOLCH | → протокол_ВОПРОСЫ_СТОРОНЫ | REG.UMOLCH | СТЫК ОК (producer-declared) |

## Правила линковки

- R-LINK-01 (ровно один производитель на вход): PASS
  все входы имеют по одному производителю или внешнему источнику
- R-LINK-02 (outputs ⊇ inputs на стыке): PASS
  разрывов нет
- R-LINK-03 (сироты): PASS
  сирот нет (CHG — мета-протокол, исключение)
- R-LINK-04 (циклы): PASS
  найдено циклов: 0; необъявленных: 0
- R-LINK-05 сверен по живому листингу 130: PASS
  ревизии совпадают по объединению листингов new/ и 130
- R-LINK-06 (REPR.* с родителем): PASS
  REPR.* в наборе 11: 0 (вёрстка — внешняя зависимость); нарушений нет

## Вердикт гейта

Разрывов: 0. Сирот: 0. Необъявленных циклов: 0.
Гейт G4: PASS, exit 0
