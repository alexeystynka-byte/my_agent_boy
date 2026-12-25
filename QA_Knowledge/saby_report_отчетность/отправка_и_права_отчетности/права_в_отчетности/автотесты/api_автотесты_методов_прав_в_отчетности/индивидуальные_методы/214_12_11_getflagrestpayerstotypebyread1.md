# 12_11 GetFlagRestPayersToTypeByRead/1
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Индивидуальные методы -> 12_11 GetFlagRestPayersToTypeByRead/1

## Общее описание и условия
? расчет флага наличия огр. по компаниям к типам на просмотр
? учитывает только ЭлО, без УБ
true - есть ограничения по компаниям 
false - все разрешено, нет ограничений
 null - запрет на тип

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметры в шагах):
require([ 'Types/source' ], function( sourc

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-комплект № 1.<br>Пользователь: юзер_апи_56/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_11.test_case_1 |
| ['ОтчетФНС', 'ИстребованиеФНС', 'RequirementFNS', 'РассылкаЭО', 'ОтчетСФР', 'DocumentSEDI', 'ДокументСЭДО', 'ОтчетРОССТАТ', 'ОтчетРПН'] | rs: [<br>?0: {<br><br>Type: "DocumentSEDI",<br>HasRestPayer: null<br><br>}<br>?1: {<br><br>Type: "RequirementFNS",<br>HasRestPayer: true<br><br>}<br>?2: {<br><br>Type: "ДокументСЭДО",<br>HasRestPayer: null<br><br>}<br>?3: {<br><br>Type: "ИстребованиеФНС",<br>HasRestPayer: true<br><br>}<br>?4: {<br><br>Type: "ОтчетРОССТАТ",<br>HasRestPayer: null<br><br>}<br>?5: {<br><br>Type: "ОтчетРПН",<br>HasRestPayer: false<br><br>}<br>?6: {<br><br>Type: "ОтчетСФР",<br>HasRestPayer: null<br><br>}<br>?7: {<br><br>Type: "ОтчетФНС",<br>HasRestPayer: true<br><br>}<br>?8: {<br><br>Type: "РассылкаЭО",<br>HasRestPayer: true<br><br>}<br>] |
| Тест-комплект № 2.<br>Пользователь: юзер_апи_5/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_11.test_case_2 |
| ['ОтчетФНС'] | rs: [<br>?0: {<br><br>Type: "ОтчетФНС",<br>HasRestPayer: true<br><br>}<br>] |
| Тест-комплект № 3.<br>Пользователь: юзер_апи_7/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_11.test_case_3 |
| ['ОтчетФНС'] | rs: [<br>?0: {<br><br>Type: "ОтчетФНС",<br>HasRestPayer: null<br><br>}<br>] |
| Тест-комплект № 4.<br>Пользователь: юзер_апи_13/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_11.test_case_4 |
| ['ОтчетФНС'] | rs: [<br>?0: {<br><br>Type: "ОтчетФНС",<br>HasRestPayer: null<br><br>}<br>] |
| Тест-комплект № 5.<br>Пользователь: юзер_апи_57/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_11.test_case_5 |
| ['DocumentSEDI', 'ДокументСЭДО'] | rs: [<br>?0: {<br><br>Type: "DocumentSEDI",<br>HasRestPayer: false<br><br>}<br>?1: {<br><br>Type: "ДокументСЭДО",<br>HasRestPayer: false<br><br>}<br>] |
| Тест-комплект № 6.<br>Пользователь: юзер_апи_28/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_11.test_case_6 |
| ['RequirementFNS'] | rs: [<br>?0: {<br><br>Type: "RequirementFNS",<br>HasRestPayer: true<br><br>}<br>] |
| Тест-комплект № 7.<br>Пользователь: юзер_апи_58/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_11.test_case_7 |
| ['ОтчетФНС'] | rs: [<br>?0: {<br><br>Type: "ОтчетФНС",<br>HasRestPayer: false<br><br>}<br>] |
| Тест-комплект № 8.<br>Пользователь: юзер_апи_58/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами: | Класс: TestAllFieldsInRecordset_DifferentMethods<br>Тест: test_check_fields_in_recordset<br>Дата-сет: data_12_11.test_case_8 |
| ['ОтчетФНС'] | rs: [<br>?0: {<br><br>Type: "ОтчетФНС",<br>HasRestPayer: null<br><br>}<br>] |
