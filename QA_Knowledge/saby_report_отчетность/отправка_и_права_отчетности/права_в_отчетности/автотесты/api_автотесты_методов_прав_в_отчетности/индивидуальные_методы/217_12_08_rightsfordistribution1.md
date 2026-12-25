# 12_08 RightsForDistribution/1
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Индивидуальные методы -> 12_08 RightsForDistribution/1

## Общее описание и условия
? Получить права доступа к рассылкам
? Вернет для типа рассылки доступ (0, 2, 6, 14) а также список плательщиков (если пустой массив = нет разрешенных, если null = все разрешены или точечно). Также вернет права на удаление
? Учитывает только ЭЛО

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметр

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_3/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_08.tk1 |
| Types: [1, 2, 3] | ?0: {<br>Type: 1,<br>Access: 0,<br>?Payers: {<br><br>Write: [],<br>Read: []<br><br>}<br>HasDelete: false<br>}<br>?1: {<br>Type: 2,<br>Access: 0,<br>?Payers: {<br><br>Write: [],<br>Read: []<br><br>}<br>HasDelete: false<br>}<br>?2: {<br>Type: 3,<br>Access: 0,<br>?Payers: {<br><br>Write: [],<br>Read: []<br><br>}<br>HasDelete: false<br>} |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_17/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_08.tk2 |
| Types: [1, 2, 3] | ?0: {<br>Type: 1,<br>Access: 2,<br>?Payers: {<br><br>Write: [],<br>Read: null<br><br>}<br>HasDelete: false<br>}<br>?1: {<br>Type: 2,<br>Access: 2,<br>?Payers: {<br><br>Write: [],<br>Read: null<br><br>}<br>HasDelete: false<br>}<br>?2: {<br>Type: 3,<br>Access: 2,<br>?Payers: {<br><br>Write: [],<br>Read: null<br><br>}<br>HasDelete: false<br>} |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_08.tk3 |
| Types: [2] | ?0: {<br>Type: 2,<br>Access: 0,<br>?Payers: {<br><br>Write: [],<br>Read: []<br><br>}<br>HasDelete: false<br>} |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_16/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_08.tk4 |
| Types: [2, 3] | ?0: {<br>Type: 2,<br>Access: 2,<br>?Payers: {<br><br>Write: [],<br>Read: null<br><br>}<br>HasDelete: false<br>}<br>?1: {<br>Type: 3,<br>Access: 6,<br>?Payers: {<br><br>Write: null,<br>Read: null<br><br>}<br>HasDelete: true<br>} |
| Тест-кейс № 5.<br>Пользователь: юзер_апи_4/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_08.tk5 |
| Types: [1, 2, 3] | ?0: {<br>Type: 1,<br>Access: 14,<br>?Payers: {<br><br>?Write: [0: 273]<br>?Read: [0: 273]<br><br>}<br>HasDelete: true<br>}<br>?1: {<br>Type: 2,<br>Access: 14,<br>?Payers: {<br><br>?Write: [<br><br>0: 273<br>]<br>?Read: [<br><br>0: 273<br>]<br><br>}<br>HasDelete: true<br>}<br>?2: {<br>Type: 3,<br>Access: 14,<br>?Payers: {<br><br>?Write: [<br><br>0: 273<br>]<br>?Read: [<br><br>0: 273<br>]<br><br>}<br>HasDelete: true<br>} |
| Тест-кейс № 6.<br>Пользователь: юзер_апи_14/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_08.tk6 |
| Types: [1, 2] | ?0: {<br>Type: 1,<br>Access: 6,<br>?Payers: {<br><br>Write: null,<br>Read: null<br><br>}<br>HasDelete: true<br>}<br>?1: {<br>Type: 2,<br>Access: 14,<br>?Payers: {<br><br>Write: null,<br>Read: null<br><br>}<br>HasDelete: false<br>} |
| Тест-кейс № 7.<br>Пользователь: юзер_апи_28/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_08.tk7 |
| Types: [1, 2, 3] | ?0: {<br>Type: 1,<br>Access: 6,<br>?Payers: {<br><br>?Write: [<br><br>0: 169<br>]<br>?Read: [<br><br>0: 169,<br>1: 182,<br>2: 273<br>]<br><br>}<br>HasDelete: false<br>}<br>?1: {<br>Type: 2,<br>Access: 2,<br>?Payers: {<br><br>Write: [ ],<br>?Read: [<br><br>0: 174,<br>1: 180,<br>2: 182,<br>3: 184,<br>4: 186,<br>5: 267,<br>6: 273<br>]<br><br>}<br>HasDelete: false<br>}<br>?2: {<br>Type: 3,<br>Access: 14,<br>?Payers: {<br><br>Write: null,<br>Read: null<br><br>}<br>HasDelete: true<br>} |
