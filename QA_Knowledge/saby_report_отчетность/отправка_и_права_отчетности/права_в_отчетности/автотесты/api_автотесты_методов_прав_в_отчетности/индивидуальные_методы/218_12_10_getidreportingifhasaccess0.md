# 12_10 GetIdReportingIfHasAccess/0
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Индивидуальные методы -> 12_10 GetIdReportingIfHasAccess/0

## Общее описание и условия
? Возвращает список с одним идентификатором участка отчетности, если к ней есть доступ.
? Метод учитывает только ЭЛО

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (без параметров):
require([ 'Types/source' ], function( source ) {
   var params = {};
   new source.SbisService({ endpoint: 'RightsManage

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_15/й1ц2у3к4е5н6 | Класс: TestOnlyResult_DifferentMethods<br>Тест: test_check_only_result<br>Дата-сет: data_12_10.tk1 |
| Выполнить запрос | result: [] |
| Тест-кейс № 2.<br>Пользователь: юзер_апи_1/й1ц2у3к4е5н6 | Класс: TestOnlyResult_DifferentMethods<br>Тест: test_check_only_result<br>Дата-сет: data_12_10.tk2 |
| Выполнить запрос | result:<br>['FNSDirection', 'PFRDirection', 'ROSSTATDirection', 'FSSDirection', 'RPNDirection', 'FSRARDirection',<br>     'UFMSDirection', 'CBDirection', 'Больничные', 'Расчет больничного'] |
