# GetUsersHasAccessToComplect
**Путь в структуре:** Saby Report (Отчетность) -> Отправка и права отчетности -> Права в отчетности -> Автотесты -> API-автотесты методов прав в отчетности -> Права доступа -> GetUsersHasAccessToComplect

## Общее описание и условия
? Списочный метод получает список пользователей имеющих права к плательщику комплекта в разрезе каждого плательщика

!!!Логины/пароли/ИД пользователей/их ФИО/документы КНД/общую папку с файлами/ИД организаций/подразделений и их название и другую полезную информацию смотри на описании корневой папки проверки (API-автотесты методов прав в отчетности)

Запрос для автотеста (поменять нужные параметры, указанные в шагах):
requirejs(['Types/source'], function(blo){
new blo.SbisService({
    endpoint: {
        co

## Шаги и ожидаемые результаты

| Шаги | Результат |
| :--- | :--- |
| Тест-кейс № 1.<br>Пользователь: юзер_апи_43/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>{'Type' : 'ОтчетФНС',<br>'SubType' : '1151001',<br>'Payers' : [267],<br>'UB': false}<br>'OnWrite': true,<br>Users' : [105932051] | Класс: Test_GetUsersHasAccessToComplect<br>Тест: test_01<br>Дата-сет: test_case_1<br><br>result: {<br>rs: [<br>],<br>meta: {<br>}<br>} |
| Тест-кейс № 2.<br>Пользователь: админ_апи_права/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>{'Type' : 'ОтчетФНС',<br>'SubType' : '1151001',<br>'Payers' : [267],<br>'UB': false}<br>'OnWrite': true,<br>'Users' : [106389896],<br>'Roles':<br>['66d540c9-de39-4e51-af60-0f35987f5dd9',<br>'bc640af2-fa25-468f-b2e5-be2786efd065',<br>'8a1deddf-1f8d-4f51-9285-ee4b2fb9fc53']} | Класс: Test_GetUsersHasAccessToComplect<br>Тест: test_01<br>Дата-сет: test_case_2<br><br>result: <br>[{'Type': 'ОтчетФНС', 'SubType': '1151001', 'Payer': 267, 'Users': [106389896], 'UB': False}] |
| Тест-кейс № 3.<br>Пользователь: админ_апи_права/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>{'Type' : 'ОтчетФНС',<br>'SubType' : '1151001',<br>'Payers' : [267],<br>'UB': false}<br>'OnWrite': true,<br>'Users' : [106389896],<br>'Roles':<br>[<br>'17785818-c158-49f6-a84d-fdb3e7ffbc6d',<br> '1388f27a-9dcc-4511-bbd0-52c7f0d9c9ee',<br>  'd07e4c2e-a6db-48cc-988b-5949a0ad48b9'<br>]} | Класс: Test_GetUsersHasAccessToComplect<br>Тест: test_01<br>Дата-сет: test_case_3<br><br>result: {<br>rs: [<br>],<br>meta: {<br>}<br>} |
| Тест-кейс № 4.<br>Пользователь: юзер_апи_13/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>{'Type' : 'ОтчетФНС',<br>'SubType' : '1151001',<br>'Payers' : [267],<br>'UB': false}<br>'OnWrite': true,<br>'Users' : [12982657],<br>'Roles':<br>[<br>''3b4813d7-8f14-4d33-a35d-1f723e056940''<br>]} | Класс: Test_GetUsersHasAccessToComplect<br>Тест: test_01<br>Дата-сет: test_case_4<br><br>[{'Type': 'ОтчетФНС', 'SubType': '1151001', 'Payer': 267, 'Users': [12982657], 'UB': False}] |
| Тест-кейс № 5.<br>Пользователь: юзер_апи_13/й1ц2у3к4е5н6<br>Выполнить запрос с параметрами:<br>{'Type' : 'ОтчетФНС',<br>'SubType' : '1151001',<br>'Payers' : [188],<br>'UB': false}<br>'OnWrite': true,<br>'Users' : [12982657],<br>'Roles':<br>[<br>''3b4813d7-8f14-4d33-a35d-1f723e056940''<br>]} | Класс: Test_GetUsersHasAccessToComplect<br>Тест: test_01<br>Дата-сет: test_case_5<br><br>[{'Type': 'ОтчетФНС', 'SubType': '1151001', 'Payer': 188, 'Users': [], 'UB': False}] |
