# 7_04 GetRestrictionByTypesOnRead/2
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Права на типы -> 7_04 GetRestrictionByTypesOnRead/2

## Общее описание и условия
? Получает наличие доступа "на просмотр" к типу, если тип разрешен/запрещен не полностью список запрещенных/разрешенных подтипов обратных от наличия доступа (тип разрешен, подтипы запрещены и наоборот) и зоны, по которым шел расчет
? Учитывает ЭЛО, УБ

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (па

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_2/й1ц2у3к4е5н6 | Класс: TestAllParamsAndDifferent_DocumentTypes<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_7_04.tk1 |
| Выполнить запрос из описания c параметрами:<br>"TypesDocuments": ["ОтчетФНС","ОтчетПФР","ОтчетФСС","ОтчетРОССТАТ","ОтчетРПН","ОтчетФСРАР","ОтчетЦБ"], <br>"UB": true | ?0: {<br>Type: "ОтчетПФР",<br>HasAccess: true,<br>SubTypes: null,<br>?Zones: [<br><br>0: "Reporting UB"<br>]<br>}<br>?1: {<br>Type: "ОтчетРОССТАТ",<br>HasAccess: true,<br>SubTypes: null,<br>?Zones: [<br><br>0: "Reporting UB"<br>]<br>}<br>?2: {<br>Type: "ОтчетРПН",<br>HasAccess: true,<br>SubTypes: null,<br>?Zones: [<br><br>0: "Reporting UB"<br>]<br>}<br>?3: {<br>Type: "ОтчетФНС",<br>HasAccess: true,<br>SubTypes: null,<br>?Zones: [<br><br>0: "Reporting UB"<br>]<br>}<br>?4: {<br>Type: "ОтчетФСРАР",<br>HasAccess: true,<br>SubTypes: null,<br>?Zones: [<br><br>0: "Reporting UB"<br>]<br>}<br>?5: {<br>Type: "ОтчетФСС",<br>HasAccess: true,<br>SubTypes: null, |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_2/й1ц2у3к4е5н6 | Класс: TestAllParamsAndDifferent_DocumentTypes<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_7_04.tk2 |
| Выполнить запрос из описания c параметрами:<br>"TypesDocuments": ["ОтчетФНС","ОтчетПФР"], <br>"UB": false | ?0: {<br><br>Type: "ОтчетПФР",<br>HasAccess: false,<br>SubTypes: null,<br>?Zones: [<br><br>0: "SFRDirection"<br>]<br><br>}<br>?1: {<br><br>Type: "ОтчетФНС",<br>HasAccess: false,<br>SubTypes: null,<br>?Zones: [<br><br>0: "FNSDirection"<br>]<br><br>} |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_19/й1ц2у3к4е5н6 | Класс: TestAllParamsAndDifferent_DocumentTypes<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_7_04.tk3 |
| Выполнить запрос из описания c параметрами:<br>"TypesDocuments": ['ОтчетФСРАР', 'ОтчетЦБ', 'ОтчетУФМС'], <br>"UB": false | ?0: {<br><br>Type: "ОтчетУФМС",<br>HasAccess: false,<br>SubTypes: null,<br>?Zones: [<br><br>0: "UFMSDirection"<br>]<br><br>}<br>?1: {<br><br>Type: "ОтчетФСРАР",<br>HasAccess: true,<br>?SubTypes: [<br><br>0: "31"<br>]<br>?Zones: [<br><br>0: "FSRARDirection"<br>]<br><br>}<br>?2: {<br><br>Type: "ОтчетЦБ",<br>HasAccess: true,<br>SubTypes: null,<br>?Zones: [<br><br>0: "CBDirection"<br>]<br><br>} |
| Тест-кейс № 4.<br>Пользователь: админ_апи_права/й1ц2у3к4е5н6 | Класс: TestAllParamsAndDifferent_DocumentTypes<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_7_04.tk4 |
| Выполнить запрос из описания c параметрами:<br>"TypesDocuments": ['НеСуществую'], <br>"UB": false | ?0: {<br>Type: "НеСуществую",<br>HasAccess: false,<br>SubTypes: null,<br>Zones: null<br>} |
