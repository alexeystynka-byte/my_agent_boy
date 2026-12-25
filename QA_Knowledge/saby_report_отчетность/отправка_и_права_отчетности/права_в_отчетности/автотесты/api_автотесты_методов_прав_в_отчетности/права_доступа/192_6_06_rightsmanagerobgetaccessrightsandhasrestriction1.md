# 6_06  RightsManagerOB.GetAccessRightsAndHasRestriction/1
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Права доступа -> 6_06  RightsManagerOB.GetAccessRightsAndHasRestriction/1

## Общее описание и условия
? Получает права по участку "Обслуживающая бухгалтерия"

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметры в шагах):
requirejs(['Types/source'], function(blo){ new blo.SbisService({ endpoint: { contract: 'RightsManagerOB'  } }).call( 'GetAccessRightsAndHasRestriction', {    "Params": {        "

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_43/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>Params: [] | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_05.test_case_1<br><br>'Access': 0, <br>'HasRestClientOB': false, <br>'MyOfficeDocs': null,<br> 'Message': 'Недостаточно прав на участке "Обслуживающая бухгалтерия"' |
| Тест-кейс № 2.<br>Пользователь: админ_апи_права/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>Params: [103971039] | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_05.test_case_2<br><br>'Access': 2, <br>'HasRestClientOB': true, <br>'MyOfficeDocs': null |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_42/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>Params: [103971716] | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_05.test_case_3<br><br>'Access': 0, <br>'HasRestClientOB': false, <br>'MyOfficeDocs': null,<br> 'Message': 'Недостаточно прав на участке "Обслуживающая бухгалтерия"' |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_46/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>Params: [] | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_05.test_case_4<br><br>'Access': 6, <br>'HasRestClientOB': true, <br>'MyOfficeDocs':[193, 195] |
| Тест-кейс № 5.<br>Пользователь: юзер_апи_47/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>Params: [] | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_05.test_case_5<br><br>'Access': 2, <br>'HasRestClientOB': false, <br>'MyOfficeDocs': [194, 234, 235, 236] |
| Тест-кейс № 6.<br>Пользователь: юзер_апи_69/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>Params: [] | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_05.test_case_6<br><br>'Access': 6, <br>'HasRestClientOB': true, <br>'MyOfficeDocs': [194, 235, 236] |
