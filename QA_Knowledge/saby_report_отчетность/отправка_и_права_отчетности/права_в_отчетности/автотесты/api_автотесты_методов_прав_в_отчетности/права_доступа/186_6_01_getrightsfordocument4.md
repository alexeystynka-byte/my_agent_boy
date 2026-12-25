# 6_01 GetRightsForDocument/4
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Права доступа -> 6_01 GetRightsForDocument/4

## Общее описание и условия
? Получает права доступа для конкретного комплекта.
? Возвращает уровень доступа к комплекту, признаки возможности удаления в корзину и отправки комплекта.
? Не вызываться с пустым типом.

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметры в шагах):
require([  'Types/source'  ], function( source

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_3/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk1 |
| TypeDoc: 'ОтчетФНС',<br>SubTypeDoc: '1151001',<br>UB: false,<br>IsGenerateMessage: true | Access: 0,<br>HasDelete: false,<br>HasSend: false,<br>СообщениеОДоступе: ПРИСУТСТВУЕТ (логическое true) |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_3/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk2 |
| TypeDoc: 'ОтчетФНС',<br>SubTypeDoc: '1151001',<br>UB: false,<br>IsGenerateMessage: false | Access: 0,<br>HasDelete: false,<br>HasSend: false,<br>СообщениеОДоступе: сообщение отсутствует в ответе |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_3/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk3 |
| TypeDoc: 'ОтчетФНС',<br>SubTypeDoc: '1151001',<br>UB: true,<br>IsGenerateMessage: true | Access: 14,<br>HasDelete: true,<br>HasSend: true,<br>СообщениеОДоступе: ОТСУТСТВУЕТ (логическое false) |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_6/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk4 |
| TypeDoc: 'ОтчетФНС',<br>SubTypeDoc: '1151001',<br>UB: false,<br>IsGenerateMessage: true | Access: 0,<br>HasDelete: false,<br>HasSend: false,<br>СообщениеОДоступе: ПРИСУТСТВУЕТ (логическое true) |
| Тест-кейс № 5.<br>Пользователь: юзер_апи_6/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk5 |
| TypeDoc: 'ОтчетФНС',<br>SubTypeDoc: '1151006',<br>UB: false,<br>IsGenerateMessage: true | Access: 2,<br>HasDelete: false,<br>HasSend: false,<br>СообщениеОДоступе: ПРИСУТСТВУЕТ (логическое true) |
| Тест-кейс № 6.<br>Пользователь: юзер_апи_11/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk6 |
| TypeDoc: 'ОтчетФНС',<br>SubTypeDoc: '1151001',<br>UB: false,<br>IsGenerateMessage: true | Access: 6,<br>HasDelete: true,<br>HasSend: false,<br>СообщениеОДоступе: ОТСУТСТВУЕТ (логическое false) |
| Тест-кейс № 7.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk7 |
| TypeDoc: 'ОтчетФНС',<br>SubTypeDoc: '1151001',<br>UB: false,<br>IsGenerateMessage: true | Access: 0,<br>HasDelete: false,<br>HasSend: false,<br>СообщениеОДоступе: ПРИСУТСТВУЕТ (логическое true) |
| Тест-кейс № 8.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk8 |
| TypeDoc: 'ОтчетФНС',<br>SubTypeDoc: '1151001',<br>UB: true,<br>IsGenerateMessage: true | Access: 14,<br>HasDelete: true,<br>HasSend: true,<br>СообщениеОДоступе: Отсутствует (логическое false) |
| Тест-кейс № 9.<br>Пользователь: юзер_апи_12/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk9 |
| TypeDoc: 'ОтчетФНС',<br>SubTypeDoc: '1151001',<br>UB: true,<br>IsGenerateMessage: false | Access: 14,<br>HasDelete: false,<br>HasSend: false,<br>СообщениеОДоступе: поле отсутствует в возвращаемом результате |
| Тест-кейс № 10.<br>Пользователь: юзер_апи_1/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk10 |
| TypeDoc: 'СправкиДляСотрудников',<br>SubTypeDoc: 'СТД-Р',<br>UB: false,<br>IsGenerateMessage: true | Access: 0,<br>HasDelete: false,<br>HasSend: false,<br>СообщениеОДоступе: Присутствует (логическое true) |
| Тест-кейс № 11.<br>Пользователь: юзер_апи_1/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestFieldsAndMessageInRecord_AccessRights<br>Тест: test_check_fields_in_record<br>Дата-сет: data_6_01.tk11 |
| TypeDoc: 'СправкиДляСотрудников',<br>SubTypeDoc: 'СТД-Р',<br>UB: true,<br>IsGenerateMessage: true | Access: 0,<br>HasDelete: false,<br>HasSend: false,<br>СообщениеОДоступе: Присутствует (логическое true) |
