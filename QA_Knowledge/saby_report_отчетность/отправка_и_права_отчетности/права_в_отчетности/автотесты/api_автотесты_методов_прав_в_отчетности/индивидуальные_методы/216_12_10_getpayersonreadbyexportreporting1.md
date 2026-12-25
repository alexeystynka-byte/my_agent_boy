# 12_10 GetPayersOnReadByExportReporting/1
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Индивидуальные методы -> 12_10 GetPayersOnReadByExportReporting/1

## Общее описание и условия
? Получает список разрешенных организаций с участков "Отчетность" и/или "Уполномочка"

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (параметры в шагах):
require(['Types/source', 'Types/entity'], function (source, entity) {
    var param1 = new entity.Record({
        adapter: 'adapter.sbis',

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-комплект № 1.<br>Пользователь: админ_апи_права/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс:<br>TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_1 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': false,<br>'IsAreaUB': false | Payers: [],<br>Message: "На вход не переданы признаки для каких участков получить организации" |
| Тест-комплект № 2.<br>Пользователь: юзер_апи_42/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_2 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': true | Payers: [],<br>Message: null |
| Тест-комплект № 3.<br>Пользователь: юзер_апи_42/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_3 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': false,<br>'IsAreaUB': true | Payers: [],<br>Message: null |
| Тест-комплект № 4.<br>Пользователь: юзер_апи_42/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_4 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': false | Payers: [],<br>Message: null |
| Тест-комплект № 5.<br>Пользователь: юзер_апи_48/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_5 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': true<br>Данный пользователь, ввиду того что на основном аккаунте слишком много ИД организаций, находится на аккаунте староеместо/й1ц2у3к4е5н6 | Важно: плательщиков может быть больше, аккаунт общий, в тесте проверяются плательщики из ответа ниже<br>Payers:<br>[132, 155, 180, 431, 450, 481, 570, 668, 739, 1140, 1153, 1172, 1242, 1482, 1494, 1607, 1640, 1662, 1740, 1812, 1817, 1878, 1934, 1994, 2199, 2243, 2251, 2257, 2456, 2467, 2480, 2777, 3043, 3053, 3110, 3165, 3328, 3346, 3354, 3363, 3381, 3405, 3416, 3432, 3436, 3446, 3603, 3666, 3695, 3709, 3728, 3745, 3756, 3800, 3840, 3855, 3867, 3873, 3974, 4097, 4107, 4199, 4205, 4208, 4215, 4225, 4379, 4635, 464 |
| Тест-комплект № 6.<br>Пользователь: юзер_апи_48/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_6 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': false,<br>'IsAreaUB': true<br>Данный пользователь находится на аккаунте староеместо/й1ц2у3к4е5н6 | Payers: []<br>Message: null |
| Тест-комплект № 7.<br>Пользователь: юзер_апи_48/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_7 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': false<br>Данный пользователь находится на аккаунте староеместо/й1ц2у3к4е5н6 | Payers: null<br>Message: null |
| Тест-комплект № 8.<br>Пользователь: юзер_апи_49/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_8 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': true | Payers: [188]<br>Message: null |
| Тест-комплект № 9.<br>Пользователь: юзер_апи_49/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_9 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': false,<br>'IsAreaUB': true | Payers: []<br>Message: null |
| Тест-комплект № 10.<br>Пользователь: юзер_апи_49/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_10 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': false | Payers: [188]<br>Message: null |
| Тест-комплект № 11.<br>Пользователь: юзер_апи_32/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_11 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': true | Payers: [220, 284, 317, 24852]<br>Message: null |
| Тест-комплект № 12.<br>Пользователь: юзер_апи_32/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_12 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': false,<br>'IsAreaUB': true | Payers: [220, 284, 317, 24852]<br>Message: null |
| Тест-комплект № 13.<br>Пользователь: юзер_апи_32/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_13 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': false | Payers: []<br>Message: null |
| Тест-комплект № 14.<br>Пользователь: юзер_апи_50/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_14 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': true | Payers: null<br>Message: null |
| Тест-комплект № 15.<br>Пользователь: юзер_апи_50/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_15 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': false,<br>'IsAreaUB': true | Payers: null<br>Message: null |
| Тест-комплект № 16.<br>Пользователь: юзер_апи_50/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_16 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': false | Payers: null<br>Message: null |
| Тест-комплект № 17.<br>Пользователь: юзер_апи_51/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_17 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': true | Payers: [180, 182, 220, 284, 317, 24852]<br>Message: null |
| Тест-комплект № 18.<br>Пользователь: юзер_апи_51/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_18 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': false,<br>'IsAreaUB': true | Payers: [180, 182, 220, 284, 317, 24852]<br>Message: null |
| Тест-комплект № 19.<br>Пользователь: юзер_апи_51/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_19 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': false | Payers: [180, 182]<br>Message: null |
| Тест-комплект № 20.<br>Пользователь: юзер_апи_2/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_20 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': true | Payers: [220]<br>Message: null |
| Тест-комплект № 21.<br>Пользователь: юзер_апи_2/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_21 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': false,<br>'IsAreaUB': true | Payers: [220]<br>Message: null |
| Тест-комплект № 22.<br>Пользователь: юзер_апи_2/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_22 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': false | Payers: []<br>Message: null |
| Тест-комплект № 23.<br>Пользователь: юзер_апи_52/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_23 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': true | Payers: [180,182,267,273,24852]<br>Message: null |
| Тест-комплект № 24.<br>Пользователь: юзер_апи_52/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_24 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': false,<br>'IsAreaUB': true | Payers: [24852]<br>Message: null |
| Тест-комплект № 25.<br>Пользователь: юзер_апи_52/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_25 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': false | Payers: null<br>Message: null |
| Тест-комплект № 25.<br>Пользователь: юзер_апи_52/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_25 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': false | Payers: [180, 182, 267, 273]<br>Message: null |
| Тест-комплект № 26.<br>Пользователь: юзер_апи_53/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_26 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': true<br>Данный пользователь, ввиду того что на основном аккаунте слишком много ИД организаций, находится на аккаунте староеместо/й1ц2у3к4е5н6 | Важно: плательщиков может быть больше, аккаунт общий, в тесте проверяются плательщики из ответа ниже<br>Payers:<br>[132, 155, 431, 450, 481, 570, 668, 739, 1130, 1140, 1153, 1172, 1242, 1482, 1600, 1607,<br>            1640, 1662, 1740, 1812, 1817, 1878, 1934, 1994, 2199, 2243, 2251, 2257, 2456, 2467,<br>            2480, 2777, 3043, 3053, 3110, 3165, 3328, 3346, 3354, 3363, 3381, 3405, 3416, 3432, 3436,<br>            3446, 3603, 3666, 3695, 3709, 3728, 3745, 3756, 3800, 3840, 3855, 3867, 3873, 3974, 4097,<br>            41 |
| Тест-комплект № 27.<br>Пользователь: юзер_апи_53/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_27 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': false,<br>'IsAreaUB': true<br>Данный пользователь находится на аккаунте староеместо/й1ц2у3к4е5н6 | Payers: [6350]<br>Message: null |
| Тест-комплект № 28.<br>Пользователь: юзер_апи_53/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_fields_in_record<br>Дата-сет: data_12_10.test_case_28 |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': false<br>Данный пользователь находится на аккаунте староеместо/й1ц2у3к4е5н6 | Payers: null<br>Message: null |
| Тест-комплект № 29. Проверка "тяжелого" запроса и сравнение результата массива.<br>Пользователь: юзер_апи_55/й1ц2у3к4е5н6<br>Выполнить запрос со следующими параметрами: | Класс: TestGetPayersOnReadByExportReporting<br>Тест: test_check_size_of_array |
| Выполнить запрос с параметрами:<br>'IsAreaELO': true,<br>'IsAreaUB': true | В результате выполнения метода для поля Payer вернулось >= 11018 записей<br>Примечание: это число организаций в аккаунте на момент написания теста. Чем их больше - тем большая нагрузка на БЛ и тем больше шансов что метод упадет, но в целом - 11к достаточно число |
