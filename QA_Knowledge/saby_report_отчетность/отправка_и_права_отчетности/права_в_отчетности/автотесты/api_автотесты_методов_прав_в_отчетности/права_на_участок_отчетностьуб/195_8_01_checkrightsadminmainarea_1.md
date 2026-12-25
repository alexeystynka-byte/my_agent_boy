# 8_01 CheckRightsAdminMainArea /1
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Права на участок Отчетность/УБ -> 8_01 CheckRightsAdminMainArea /1

## Общее описание и условия
? Проверяет наличие прав администратора на главной зоне участка
? Учитывает ЭЛО, УБ

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметры в шагах):
require([ 'Types/source' ], function( source ) { 
   var params = {
      UB: false
   };
   new source.SbisService({ endpoint: 'RightsManagerELO', })

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_12/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_MainAreaAccess<br>Тест: test_check_fields_in_record<br>Дата-сет: data_8_01.tk1 |
| UB: false | HasAccess: false,<br>MessageAccess: ПРИСУТСТВУЕТ |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_12/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_MainAreaAccess<br>Тест: test_check_fields_in_record<br>Дата-сет: data_8_01.tk2 |
| UB: true | HasAccess: true,<br>MessageAccess: ОТСУТСТВУЕТ |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_9/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_MainAreaAccess<br>Тест: test_check_fields_in_record<br>Дата-сет: data_8_01.tk3 |
| UB: false | HasAccess: true,<br>MessageAccess: ОТСУТСТВУЕТ |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_24/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_MainAreaAccess<br>Тест: test_check_fields_in_record<br>Дата-сет: data_8_01.tk4 |
| UB: false | HasAccess: false,<br>MessageAccess: ПРИСУТСТВУЕТ |
| Тест-кейс № 5.<br>Пользователь: юзер_апи_24/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_MainAreaAccess<br>Тест: test_check_fields_in_record<br>Дата-сет: data_8_01.tk5 |
| UB: true | HasAccess: false,<br>MessageAccess: ПРИСУТСТВУЕТ |
