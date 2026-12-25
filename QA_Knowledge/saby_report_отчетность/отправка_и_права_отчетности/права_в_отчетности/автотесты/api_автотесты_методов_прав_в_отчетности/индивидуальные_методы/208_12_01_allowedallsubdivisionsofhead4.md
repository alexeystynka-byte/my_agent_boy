# 12_01 AllowedAllSubdivisionsOfHead/4
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Индивидуальные методы -> 12_01 AllowedAllSubdivisionsOfHead/4

## Общее описание и условия
? Определяет по типу, подтипу и плательщику (может быть как голова так и обособка) разрешены ли все подразделения головы и сообщение о доступ

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметры в шагах):
require([ 'Types/source' ], function( source ) {
   var params = {
      TypeDocument: '',

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_17/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_DifferentMethods<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_01.tk1 |
| TypeDocument: 'ОтчетФНС',<br>SubTypeDocument: '1151006',<br>Payer: 267,<br>UB: false | Access: false,<br>MessageOfAccess: ПРИСУТСТВУЕТ |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_5/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_DifferentMethods<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_01.tk2 |
| TypeDocument: 'ОтчетФНС',<br>SubTypeDocument: '1151006',<br>Payer: 267,<br>UB: false | Access: false,<br>MessageOfAccess: ПРИСУТСТВУЕТ |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_26/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_DifferentMethods<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_01.tk3 |
| TypeDocument: 'ОтчетФНС',<br>SubTypeDocument: '1151006',<br>Payer: 273,<br>UB: false | Access: true,<br>MessageOfAccess: ОТСУТСТВУЕТ |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_26/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_DifferentMethods<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_01.tk4 |
| TypeDocument: 'ОтчетФНС',<br>SubTypeDocument: '1151006',<br>Payer: 220,<br>UB: true | Access: false,<br>MessageOfAccess: ПРИСУТСТВУЕТ |
| Тест-кейс № 5.<br>Пользователь: юзер_апи_7/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_DifferentMethods<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_01.tk5 |
| TypeDocument: 'ОтчетФНС',<br>SubTypeDocument: '1151006',<br>Payer: 284,<br>UB: true | Access: true,<br>MessageOfAccess: ОТСУТСВУЕТ |
| Тест-кейс № 6.<br>Пользователь: юзер_апи_1/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_DifferentMethods<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_01.tk6 |
| TypeDocument: 'СправкиДляСотрудников',<br>SubTypeDocument: 'СТД-Р',<br>Payer: 267,<br>UB: false | Access: false,<br>MessageOfAccess: ПРИСУТСТВУЕТ |
| Тест-кейс № 7.<br>Пользователь: юзер_апи_1/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_DifferentMethods<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_01.tk7 |
| TypeDocument: 'СправкиДляСотрудников',<br>SubTypeDocument: 'СТД-Р',<br>Payer: 267,<br>UB: true | Access: false,<br>MessageOfAccess: ПРИСУТСТВУЕТ |
