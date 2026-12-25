# 12_02 CheckRightsReporting/0
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Индивидуальные методы -> 12_02 CheckRightsReporting/0

## Общее описание и условия
? Проверяет доступности участка "Отчетность":
- отчетность хоть как-то да разрешена
- наличие прав администратора на "Отчетность"
- список зон доступа для страницы "Куда и что сдавать"
? Только для ЭлО

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста:
require([ 'Types/source' ], function(  source ) {

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_DifferentMethods<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_02.tk1 |
| Сделать запрос | HasAccess: false,<br>HasAdminRights: false,<br>?ZonesWhereWhatSend: [<br><br>0: "Only real outcoming report"<br>] |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_11/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_DifferentMethods<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_02.tk2 |
| Сделать запрос | HasAccess: true,<br>HasAdminRights: false,<br>?ZonesWhereWhatSend: [<br><br>0: "Only real outcoming report"<br>] |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_9/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_DifferentMethods<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_02.tk3 |
| Сделать запрос | HasAccess: true,<br>HasAdminRights: true,<br>?ZonesWhereWhatSend: [<br><br>0: "Only real outcoming report"<br>] |
