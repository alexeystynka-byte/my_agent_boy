# RightsManagerELO.GetFlagRestPayersToTypeByRead/1
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Права на типы -> RightsManagerELO.GetFlagRestPayersToTypeByRead/1

## Общее описание и условия
? Расчет флага наличия огр. по компаниям к типам на просмотр
? Объект для работы с системой прав в ЭлО
? Значения в поле HasRestPayer: true - есть ограничения по компаниям; false - все разрешено, нет ограничений; null - запрет на тип

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметры в шагах):

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_3/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: Test_GetFlagRestPayersToTypeByRead<br>Тест: test_01<br>Дата-сет: test_case_1 |
| Types:<br>['ОтчетФНС', 'RequirementRPN', 'DocumentSEDI'] | [{'Type': 'DocumentSEDI', 'HasRestPayer': False},<br> {'Type': 'RequirementRPN', 'HasRestPayer': False},<br> {'Type': 'ОтчетФНС', 'HasRestPayer': None}] |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_5/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: Test_GetFlagRestPayersToTypeByRead<br>Тест: test_01<br>Дата-сет: test_case_2 |
| Types:<br>['ОтчетСФР'] | [{'Type': 'ОтчетСФР', 'HasRestPayer': True}] |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_7/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: Test_GetFlagRestPayersToTypeByRead<br>Тест: test_01<br>Дата-сет: test_case_3 |
| Types:<br>['ОтчетФНС', 'RequirementRPN', 'DocumentSEDI'] | [{'Type': 'DocumentSEDI', 'HasRestPayer': None},<br> {'Type': 'RequirementRPN', 'HasRestPayer': None},<br> {'Type': 'ОтчетФНС', 'HasRestPayer': None}] |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_11/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: Test_GetFlagRestPayersToTypeByRead<br>Тест: test_01<br>Дата-сет: test_case_4 |
| Types:<br>['ОтчетФНС', 'RequirementRPN', 'DocumentSEDI', 'ОтчетФСРАР', 'ОтчетЦБ', 'ОтчетРОССТАТ'] | [<br>        {'Type': 'DocumentSEDI', 'HasRestPayer': False},<br>        {'Type': 'RequirementRPN', 'HasRestPayer': None},<br>        {'Type': 'ОтчетРОССТАТ', 'HasRestPayer': True},<br>        {'Type': 'ОтчетФНС', 'HasRestPayer': False},<br>        {'Type': 'ОтчетФСРАР', 'HasRestPayer': False},<br>        {'Type': 'ОтчетЦБ', 'HasRestPayer': False}]<br>] |
| Тест-кейс № 5.<br>Пользователь: юзер_апи_13/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: Test_GetFlagRestPayersToTypeByRead<br>Тест: test_01<br>Дата-сет: test_case_5 |
| Types:<br>['ОтчетФНС'] | [{'Type': 'ОтчетФНС', 'HasRestPayer': None}] |
| Тест-кейс № 6.<br>Пользователь: юзер_апи_16/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: Test_GetFlagRestPayersToTypeByRead<br>Тест: test_01<br>Дата-сет: test_case_6 |
| Types:<br>['ОтчетФНС', 'ОтчетМинтруд', 'RequirementFNS'] | [{'Type': 'RequirementFNS', 'HasRestPayer': False},<br> {'Type': 'ОтчетМинтруд', 'HasRestPayer': None},<br> {'Type': 'ОтчетФНС', 'HasRestPayer': None}] |
| Тест-кейс № 7.<br>Пользователь: юзер_апи_1/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: Test_GetFlagRestPayersToTypeByRead<br>Тест: test_01<br>Дата-сет: test_case_7 |
| Types:<br>['ОтчетФНС'] | [{'Type': 'ОтчетФНС', 'HasRestPayer': True}] |
