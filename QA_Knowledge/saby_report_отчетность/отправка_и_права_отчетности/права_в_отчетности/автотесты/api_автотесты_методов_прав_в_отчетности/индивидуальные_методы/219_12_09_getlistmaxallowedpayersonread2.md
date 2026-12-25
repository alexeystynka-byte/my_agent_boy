# 12_09 GetListMaxAllowedPayersOnRead/2
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Индивидуальные методы -> 12_09 GetListMaxAllowedPayersOnRead/2

## Общее описание и условия
? Получить список максимально разрешенных плательщиков на просмотр для переданного списка типов: подтипов
? Учитывает ЭЛО и УБ
? Для поля Subdivisions: список разрешенных обособок головы: [] - запрещены все ОП, null - разрешены все ОП

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметры в шагах):

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-комплект № 1.<br>Пользователь: юзер_апи_28/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_09.tk1 |
| 'Params' (вставить в словарь 'd'):<br>[['ОтчетФНС', '1151001']],<br>'UB': false | ?0: {<br>Head: 169,<br>HasAccessToHead: true,<br>Subdivisions: [<br>]<br>}<br>?1: {<br>Head: 174,<br>HasAccessToHead: false,<br>?Subdivisions: [<br><br>0: 182<br>]<br>}<br>?2: {<br>Head: 267,<br>HasAccessToHead: false,<br>?Subdivisions: [<br><br>0: 273<br>]<br>} |
| Тест-комплект № 2.<br>Пользователь: юзер_апи_3/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_09.tk2 |
| 'Params' (вставить в словарь 'd'):<br>[['ОтчетФНС', '1151001']],<br>'UB': false | result: [] |
| Тест-комплект № 3.<br>Пользователь: юзер_апи_3/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_09.tk3 |
| 'Params' (вставить в словарь 'd'):<br>[['ОтчетФНС', '1151001']],<br>'UB': true | 0: {<br><br>Head: 188,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?1: {<br><br>Head: 169,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?2: {<br><br>Head: 317,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?3: {<br><br>Head: 388,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?4: {<br><br>Head: 174,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?5: {<br><br>Head: 267,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?6: {<br><br>Head: 284,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?7: {<br><br>Head: 373,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?8: {<br><br>He |
| Тест-комплект № 4.<br>Пользователь: юзер_апи_6/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_09.tk4 |
| 'Params' (вставить в словарь 'd'):<br>[<br>['ОтчетФНС', '1151001'],<br>['ОтчетПФР', 'КомплектСЗВ-М']<br>],<br>'UB': false | ?0: {<br><br>Head: 188,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?1: {<br><br>Head: 169,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?2: {<br><br>Head: 174,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?3: {<br><br>Head: 267,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>} |
| Тест-комплект № 5.<br>Пользователь: юзер_апи_4/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_09.tk5 |
| 'Params' (вставить в словарь 'd'):<br>[<br>['ОтчетФНС', '1151001'],<br>['ОтчетПФР', 'КомплектСЗВ-М']<br>],<br>'UB': false | ?0: {<br>Head: 267,<br>HasAccessToHead: false,<br>?Subdivisions: [<br><br>0: 273<br>]<br>} |
| Тест-комплект № 6.<br>Пользователь: юзер_апи_1/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_09.tk6 |
| 'Params' (вставить в словарь 'd'):<br>[<br>['СправкиДляСотрудников', 'СТД-Р']<br>],<br>'UB': false | ?0: {<br><br>Head: 188,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?1: {<br><br>Head: 169,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?2: {<br><br>Head: 174,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>}<br>?3: {<br><br>Head: 267,<br>HasAccessToHead: true,<br>Subdivisions: null<br><br>} |
