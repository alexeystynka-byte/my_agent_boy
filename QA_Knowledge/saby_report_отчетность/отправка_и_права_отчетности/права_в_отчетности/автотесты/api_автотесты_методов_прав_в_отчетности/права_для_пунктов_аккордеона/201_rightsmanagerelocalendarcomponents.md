# RightsManagerELO.CalendarComponents
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Права для пунктов аккордеона -> RightsManagerELO.CalendarComponents

## Общее описание и условия
? Возвращает конфигурацию для компонентов календаря: в разрезе участков типы документов отчетности.
Если передать None в вх. параметры - в результате будет по всем, которые есть в конфигурации прав
? UUID'ы всегда постоянные: они зашиты прямо в код

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (парам

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Метод не требует наличия прав к зонам отчетности, поэтому проверка вызовов идёт от сотрудника со стандартными ограничениями |  |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestCalendarComponents<br>Тест: test_01<br>Дата-сет: test_case_1 |
| 'UuidComponent': '98b0bd4c-a5db-88cf-6a94-91c0f9e36ea3' | [{'UuidComponent': '98b0bd4c-a5db-88cf-6a94-91c0f9e36ea3',<br>  'Data': [{'IdArea': 'FNSDirection', 'Types': ['ОтчетФНС']},<br>           {'IdArea': 'SFRDirection', 'Types': ['ОтчетСФР', 'ОтчетПФР', 'ОтчетФСС']},<br>           {'IdArea': 'ROSSTATDirection', 'Types': ['ОтчетРОССТАТ']},<br>           {'IdArea': 'RPNDirection', 'Types': ['ОтчетРПН']},<br>           {'IdArea': 'FSRARDirection', 'Types': ['ОтчетФСРАР']},<br>           {'IdArea': 'CBDirection', 'Types': ['ОтчетЦБ']}]}] |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestCalendarComponents<br>Тест: test_01<br>Дата-сет: test_case_2 |
| 'UuidComponent':<br>a8099283-e672-4a3b-a349-dec633385a0f | [{'UuidComponent': 'a8099283-e672-4a3b-a349-dec633385a0f',<br>  'Data': [{'IdArea': 'FNSDirection', 'Types': ['ОтчетФНС']}]}] |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestCalendarComponents<br>Тест: test_01<br>Дата-сет: test_case_3 |
| 'UuidComponent':<br>c29c877b-fe5b-4572-bb8b-3a6176ccbd58 | [{'UuidComponent': 'c29c877b-fe5b-4572-bb8b-3a6176ccbd58',<br>  'Data': [{'IdArea': 'SFRDirection', 'Types': ['ОтчетСФР', 'ОтчетПФР', 'ОтчетФСС']}]}] |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestCalendarComponents<br>Тест: test_01<br>Дата-сет: test_case_4 |
| 'UuidComponent':<br>34b04616-689e-4e6f-8a7b-a0649f61a475 | [{'UuidComponent': '34b04616-689e-4e6f-8a7b-a0649f61a475',<br>  'Data': [{'IdArea': 'ROSSTATDirection', 'Types': ['ОтчетРОССТАТ']}]}] |
| Тест-кейс № 5.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestCalendarComponents<br>Тест: test_01<br>Дата-сет: test_case_5 |
| 'UuidComponent':<br>a96f85bf-cd59-4578-a22e-90ccb71ccace | [{'UuidComponent': 'a96f85bf-cd59-4578-a22e-90ccb71ccace',<br>  'Data': [{'IdArea': 'RPNDirection', 'Types': ['ОтчетРПН']}]}] |
| Тест-кейс № 6.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestCalendarComponents<br>Тест: test_01<br>Дата-сет: test_case_6 |
| 'UuidComponent':<br>22422a4c-9a76-42a5-bd6f-89258908f1ae | [{'UuidComponent': '22422a4c-9a76-42a5-bd6f-89258908f1ae',<br>  'Data': [{'IdArea': 'FSRARDirection', 'Types': ['ОтчетФСРАР']}]}] |
| Тест-кейс № 7.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestCalendarComponents<br>Тест: test_01<br>Дата-сет: test_case_7 |
| 'UuidComponent':<br>a96d76b1-b893-4207-b99a-bea1f432d9b9 | [{'UuidComponent': 'a96d76b1-b893-4207-b99a-bea1f432d9b9',<br>  'Data': [{'IdArea': 'CBDirection', 'Types': ['ОтчетЦБ']}]}] |
