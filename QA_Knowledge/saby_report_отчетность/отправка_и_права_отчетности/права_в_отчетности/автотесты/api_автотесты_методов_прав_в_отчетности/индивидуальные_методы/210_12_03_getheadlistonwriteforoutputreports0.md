# 12_03 GetHeadListOnWriteForOutputReports/0
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Индивидуальные методы -> 12_03 GetHeadListOnWriteForOutputReports/0

## Общее описание и условия
? Возвращает список максимально разрешенных ГО "на изменение" для исходящих отчетов
? Учитывает только ЭЛО

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста:
require([ 'Types/source' ], function( source ) {
   var params = {};
   new source.SbisService({ endpoint: 'RightsManagerELO', }).call('GetHeadList

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_3/й1ц2у3к4е5н6 | Класс: TestGetHeadListOnWriteForOutputReports<br>Тест: test_check_only_result<br>Дата-сет: data_12_03.tk1 |
| Выполнить запрос | result: [188, 169, 174, 267] |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_17/й1ц2у3к4е5н6 | Класс: TestGetHeadListOnWriteForOutputReports<br>Тест: test_check_only_result<br>Дата-сет: data_12_03.tk2 |
| Выполнить запрос | result: [] |
| Тест-кейс № 3.<br>Пользователь: юзер_апи_5/й1ц2у3к4е5н6 | Класс: TestGetHeadListOnWriteForOutputReports<br>Тест: test_check_only_result<br>Дата-сет: data_12_03.tk3 |
| Выполнить запрос | result: [267] |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_14/й1ц2у3к4е5н6 | Класс: TestGetHeadListOnWriteForOutputReports<br>Тест: test_check_only_result<br>Дата-сет: data_12_03.tk4 |
| Выполнить запрос | result: [188, 169, 174, 267] |
| Тест-кейс № 5.<br>Пользователь: юзер_апи_16/й1ц2у3к4е5н6 | Класс: TestGetHeadListOnWriteForOutputReports<br>Тест: test_check_only_result<br>Дата-сет: data_12_03.tk5 |
| Выполнить запрос | result: [188, 169, 174, 267] |
| Тест-кейс № 6.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6 | Класс: TestGetHeadListOnWriteForOutputReports<br>Тест: test_check_only_result<br>Дата-сет: data_12_03.tk6 |
| Выполнить запрос | result: [] |
