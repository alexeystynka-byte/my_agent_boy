# 7_03 GetForbiddenSubtypesByTypesOnRead/2
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Права на типы -> 7_03 GetForbiddenSubtypesByTypesOnRead/2

## Общее описание и условия
? Возвращает доступ к типу и запрещенные подтипы, если тип частично запрещен.
? Если тип запрещен полностью, то список запрещенных подтипов возвращает null.
? Учитывает ЭЛО и УБ

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметры в шагах):
require([ 'Types/source' ], function( source ) {
   var

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_18/й1ц2у3к4е5н6 | Класс: TestAllParamsAndDifferent_DocumentTypes<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_7_03.tk1 |
| Выполнить запрос из описания c параметрами:<br>{"TypesDocuments": ['ОтчетФНС', 'ОтчетПФР', 'ЗапросФНС', 'ПисьмоФНС', 'РассылкаЭО', 'RequirementFNS',<br>                    'ЗапросПФР', 'ПисьмоПФР', 'ПенсияПФР', 'РетроконверсияПФР', 'ОтчетРОССТАТ',<br>                    'ПисьмоРОССТАТ', 'ОтчетФСС', 'РеестрФСС', 'ОтчетРПН', 'ОтчетУФМС', 'ОтчетФСРАР',<br>                    'ОтчетЦБ'], <br>"UB": false} | Примечание: для типов, которые находятся в списке зарезервированных эталонов, нужно проверять только то, что подтипы из списка эталонов присутствуют в ответе. Также порядок самих дата-сетво может отличаться, необходимо искать по типам<br>-------------------------<br>[{'Type': 'ОтчетФНС', 'HasAccess': True,<br>  'ForbiddenSubTypes': 'Данный параметр сравнивается в отдельной функции'},<br> {'Type': 'ОтчетПФР', 'HasAccess': True,<br>  'ForbiddenSubTypes': 'Данный параметр сравнивается в отдельной функции'}, {<br>     'Type': 'З |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_19/й1ц2у3к4е5н6 | Класс: TestAllParamsAndDifferent_DocumentTypes<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_7_03.tk2 |
| Выполнить запрос из описания c параметрами:<br>{"TypesDocuments": ['ОтчетФСРАР', 'ОтчетЦБ', 'ОтчетУФМС'], <br>"UB": false} | ?0: {<br><br>Type: "ОтчетУФМС",<br>HasAccess: false,<br>ForbiddenSubTypes: null<br><br>}<br>?1: {<br><br>Type: "ОтчетФСРАР",<br>HasAccess: true,<br>?ForbiddenSubTypes: [<br><br>0: "31"<br>]<br><br>}<br>?2: {<br><br>Type: "ОтчетЦБ",<br>HasAccess: true,<br>ForbiddenSubTypes: null<br><br>} |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_19/й1ц2у3к4е5н6 | Класс: TestAllParamsAndDifferent_DocumentTypes<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_7_03.tk3 |
| Выполнить запрос из описания c параметрами:<br>{"TypesDocuments": ['ОтчетФСРАР'], <br>"UB": true} | ?0: {<br>Type: "ОтчетФСРАР",<br>HasAccess: false,<br>ForbiddenSubTypes: null<br>} |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_2/й1ц2у3к4е5н6 | Класс: TestAllParamsAndDifferent_DocumentTypes<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_7_03.tk4 |
| Выполнить запрос из описания c параметрами:<br>{"TypesDocuments": ['ОтчетФНС', 'ОтчетПФР', 'ЗапросФНС', 'ПисьмоФНС', 'РассылкаЭО', 'RequirementFNS',<br>                    'ЗапросПФР', 'ПисьмоПФР', 'ПенсияПФР', 'РетроконверсияПФР', 'ОтчетРОССТАТ',<br>                    'ПисьмоРОССТАТ', 'ОтчетФСС', 'РеестрФСС', 'ОтчетРПН', 'ОтчетУФМС', 'ОтчетФСРАР',<br>                    'ОтчетЦБ', 'ТрудовыеКнижкиПФР'], <br>"UB": true} | ?0: {<br><br>Type: "ЗапросПФР",<br>HasAccess: true,<br>ForbiddenSubTypes: null<br><br>}<br>?1: {<br><br>Type: "ЗапросФНС",<br>HasAccess: true,<br>ForbiddenSubTypes: null<br><br>}<br>?2: {<br><br>Type: "RequirementFNS",<br>HasAccess: true,<br>ForbiddenSubTypes: null<br><br>}<br>?3: {<br><br>Type: "ОтчетПФР",<br>HasAccess: true,<br>ForbiddenSubTypes: null<br><br>}<br>?4: {<br><br>Type: "ОтчетРОССТАТ",<br>HasAccess: true,<br>ForbiddenSubTypes: null<br><br>}<br>?5: {<br><br>Type: "ОтчетРПН",<br>HasAccess: true,<br>ForbiddenSubTypes: null<br><br>}<br>?6: {<br><br>Type: "ОтчетУФМС",<br>HasAccess: true,<br>ForbiddenSubTypes: null<br><br>}<br>?7: {<br><br>Type: "От |
