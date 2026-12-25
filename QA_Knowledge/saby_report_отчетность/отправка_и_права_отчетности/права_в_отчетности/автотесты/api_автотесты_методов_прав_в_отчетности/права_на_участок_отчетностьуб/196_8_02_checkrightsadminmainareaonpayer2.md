# 8_02 CheckRightsAdminMainAreaOnPayer/2
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Права на участок Отчетность/УБ -> 8_02 CheckRightsAdminMainAreaOnPayer/2

## Общее описание и условия
Проверяет уровень доступа полный с настройками на главной зоне участка (Отчетность или УБ) для конкретного плательщика

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметры в шагах):
require([ 'Types/source' ], function( source ) {
   var params = {
      IDPayer: '',
      UB: true
   };
   new s

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_25/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_MainAreaAccess<br>Тест: test_check_fields_in_record<br>Дата-сет: data_8_02.tk1 |
| IDPayer: '273',<br>UB: false | HasAccess: true,<br>MessageAccess: ОТСУТСТВУЕТ |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_25/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_MainAreaAccess<br>Тест: test_check_fields_in_record<br>Дата-сет: data_8_02.tk2 |
| IDPayer: '273',<br>UB: true | HasAccess: false,<br>MessageAccess: ПРИСУТСТВУЕТ |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_25/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_MainAreaAccess<br>Тест: test_check_fields_in_record<br>Дата-сет: data_8_02.tk3 |
| IDPayer: '317',<br>UB: true | HasAccess: true,<br>MessageAccess: ОТСУТСТВУЕТ |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_4/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_MainAreaAccess<br>Тест: test_check_fields_in_record<br>Дата-сет: data_8_02.tk4 |
| IDPayer: '273',<br>UB: false | HasAccess: true,<br>MessageAccess: ОТСУТСТВУЕТ |
| Тест-кейс № 5.<br>Пользователь: юзер_апи_4/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_MainAreaAccess<br>Тест: test_check_fields_in_record<br>Дата-сет: data_8_02.tk5 |
| IDPayer: '267',<br>UB: false | HasAccess: false,<br>MessageAccess: ПРИСУТСТВУЕТ |
