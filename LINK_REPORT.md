# LINK_REPORT.md — сохранённый результат предыдущей проверки перетекания

**Актуальность:** НЕ ПОДТВЕРЖДЁН для текущего HEAD. Прежний PASS относится к предыдущему набору контрактов. После изменения контракта VOPROSY 212 требуется воспроизводимый запуск линкера. Скрипт линкера в репозитории отсутствует; поэтому этот файл не является текущим доказательством PASS.

Модулей: 11. Стыков в текущей схеме: 15 (13 прежних + 2 явно объявленных входа VOPROSY 212).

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
| протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ | REG.UMOLCH | → protokol_VOPROSY_AS_DOKAZATELSTVO | REG.UMOLCH | СТЫК ОБЪЯВЛЕН; НЕ ПРОВЕРЕН (revision 212) |
| протокол_УМОЛЧАНИЯ_И_ИСКАЖЕНИЯ | REG.ISKAZH | → protokol_VOPROSY_AS_DOKAZATELSTVO | REG.ISKAZH | СТЫК ОК (declared in revision 212) |

## Правила линковки

- R-LINK-01 (ровно один производитель на вход): NOT RE-RUN
  все входы имеют по одному производителю или внешнему источнику
- R-LINK-02 (outputs ⊇ inputs на стыке): NOT RE-RUN
  разрывов нет
- R-LINK-03 (сироты): NOT RE-RUN
  сирот нет (CHG — мета-протокол, исключение)
- R-LINK-04 (циклы): NOT RE-RUN
  найдено циклов: 0; необъявленных: 0
- R-LINK-05 (family-max по GitHub main): NOT RE-RUN
  требуется повторная проверка текущего дерева GitHub и синхронизации узла 130
- R-LINK-06 (REPR.* с родителем): NOT RE-RUN
  REPR.* в наборе 11: 0 (вёрстка — внешняя зависимость); нарушений нет

## Вердикт гейта

Прежний результат: разрывов 0, сирот 0, необъявленных циклов 0 (не подтверждён для текущего HEAD).
Гейт G4: NOT VERIFIED — ожидает воспроизводимого запуска.
