## Тема: «Разработка средств информационной поддержки онлайн-школы»
**Цель исследования** – автоматизация процессов деятельности онлайн-школы.<p>
**Объект исследования** – процессы деятельности онлайн-школы.<p>
**Предмет исследования** – информационная поддержка процессов деятельности онлайн-школы.<p>


_Разберем процесс взаимодействия преподавателя и ученика с помощью диаграмм UML различных видов._ <p>

### Диаграмма вариантов использования (UseCase diagram)

В данном процессе присутствуют два действующих лица – **ученик** и **преподаватель**. Преподавателю доступен следующий набор действий: заполнение расписания, добавление домашнего задания и проведение самого урока. Ученику доступен только просмотр дневника, так как он отображается в следствии двух действий преподавателя. <p>


![UML USECASE](http://www.plantuml.com/plantuml/png/dP4nReD044NxFSN8bLtO9uWYIxw2Bu1iaY0vHbfl-fWKIU4-POfSO8LO1K60AypSA9z1A2sY6Odvxt_-QBSN5rdtydmof_Z1aKl99ezFZew9ZGykISz49ZgurDAEeWij-5lUEN339LUBKTeFqfUyGkguvO8zv-mbmtSjDu1cgN8hL_x5p7eKyqPW6r3v4BcYkys6blp9NeFgVgqS31xc3fHNDgncPPQW_KYrC7hvK3eG_u0e_kFDdjRh-ybjb9xpdz6enw1raAjaN9AywQ92avqYq-u5letFHxpf7m00)

### Диаграмма последовательности (Sequence diagram)
Данная диаграмма отображает взаимодействия между пользователем (преподавателем), самим разрабатываемым приложением и сервером с базой данных. Приложение работает на протяжении всего времени взаимодействия с пользователем. В свою очередь, любой запрос пользователя активирует сервер и деактивирует в тот момент, когда через него проходит результат выполненной операции. База данных активируется первым запросом и работает до завершения использования приложения пользователем. <p>

![UML SEQUENCE](http://www.plantuml.com/plantuml/png/tLJBIiD05DtFLrowzmTSI7zbsWuOD4b9fdLh5LIe8491DrhzWnYDZNsalt3dZpmpGqb9LkhEpP0xS-wvvzm3wQPQ9deKdf8GwKaG3MKYGmhZAEuV9t6eI2SZHKBsTPnGX-Vcd0lUSiKVd77EcRb0lJAt7P8fZLALa0253lh1K4RQTt39AtHy0hd1T-6mPwhNXBvo0N1kJmS1svZ4G6hPawa2u9vdP6vuoHL6JXt6lGYhBnXBhJojqt5mP8j3uXdWRqxjQgU08B_YDMTWs-3odIlY1MVE5H3cZWIQmU55WEK1Brl8gyo40Cc8ItIiBUCFM6kXtfmzCSNRm9Gd4EHcQhbyqyOMTPUtQyzzRIyOjZ2NDWVaWKm8D5kxHnHNa5RMas3BjipTQs6dc6kuGT7WmAKtpBd35Tv2ctgtAXy_k9_HZ9LRI1rwUrzVn3bikZftDqjO7QZ6YXffFhQsxgHC8Ah4-RlusaH_JEnVPTJU2vT2q7vKpcqhk_qBp1UYgw81_ZNV)

### Диаграмма развёртывания (Deployment diagram)
Данная диаграмма показывает взаимодействие компонентов всей системы приложения. Все запросы пользователя отправляются через интерфейс программы по НТТP API протоколу, который направляет его на локально-присоединенную базу данных. <p>

![UML DEPLOYMENT](http://www.plantuml.com/plantuml/png/hP6nIWD168JxVOgVL5hSE-Gk8YU810nOYCLoj-gHkztmtqOB4Q9O2Aa42rlV82WfOdBn5MRVoDsew3LMDZCm_-p7m7PhAzcEgv94FIpqIBAiA3FLo6YbBLsHI6GsF6CprddFb8RfwBomYaJCR2u_awJq5Lyqd2jkHTU_gOMsYazbflw1-hFm60zu9ApHO8aP5cWYTuyt7opTz8HaJJj9k_-4njrYxYRk3dCit0tXtKsmnglN6LPOkUcVmDrU6_WSO7W9khaVAhvGJ69hcphfOD2dkB_N2OUKX7yR1K-zVVU-FABz-814a6Wpkgjqxd_c0m00)

### Диаграмма классов (Class diagram)

**Потоки** <p>

Диаграмма потоков описывает данные, которые поступают на вход, управляют процессом и получаются в результате его завершения. Таким образом, получив на вход структуру расписания уроков и записи домашнего задания, программа отразит их в дневнике. Вся эта система руководствуется ФЗ Об образовании в РФ. <p>

![UML CLASS Потоки](http://www.plantuml.com/plantuml/png/TP6npX9158NxUOeR-h_HmiP2iQAoj2J3xYWRTdV8x18BDK7GH4CYYJ5Igj47s22hYBAymfbNy4cyuymY6Fu6kETyd9apjnWb-LWQcL6KogAW9oIwCXezCdgIn_TqgWqz62Qb8d7N6FtOAzsK4GQrYPKvavwH43webvCig8EtzYKQREpIliOMFpeK_FkJiWKMro2P31cVSR1JL5ZZ9qDl_iDALOIeZwZiSnomvSyAUwRg8pKsEb2Vt66eEV5RIn4B3Nxntr-XnbSqXE_iRRnlbwSfWrHbFkWBLlJxnViRjsvsWfta3yCPTcQdTeuTVy_TtNs2H_gnBANdthaJiBSBrAUr-_huEcpNVAlzMUL_0IjKeV2MiEOUZiVQyTZ1XGfyG6DdQB1ZvlRJgoktcmkgsyW5sMr1z78_k8AdWwyYdEmalmjnD9pcNrvmZ1_RUYByy6hxi89lyLVmmMAOn8eobGsKASXFKMAYL55hbKCTitL7vV4aI_y0)

**Роль** <p>

Схема ролей, которые существуют в системе приведена ниже. Выделяются такие отдельные действующие роли как администратор, преподаватель, ученик и само приложение. <p>

![UML CLASS Роли](http://www.plantuml.com/plantuml/png/dPB1IiD048Rl-nH3xda33xK-XEUOB2PqavNT50ygr7fGKD2ZU57m1O8qcZPDVOMPD_B7s4CLGNlyPx_vPYPauCl8bUFSA3_AYgF8HJd59lAUJaWDetXqwEouIFQiiOxsqwpKf7QTiyTzPMY00BGkqMwZT4PAyHElk9KRsZaDGmhu0N795NSyuueGEcuHvzo5SiMBJ_Ww-DR6ptB9DT265_H3US-TdCjK9d81DJ2P4h-0UUCPubpmYDp8RK3ghnkivNUWbfYBsVqGhc1RoMGBroEwQtv75JGsWWaPby3rdpCsX0stO5w_Fa_z-n9AfLcYATVvWNQU-XHdBZQQrazbQXEl1hf8y3jy0000)

**Модуль** <p>

Модуль программы при обработки данных также представлен с помощью экранных форм, печатных форм и самого модуля обработки. Экранной формой выступает вид дневника, а печатными его поля, т.е.  расписание, оценки и домашнее задание. <p>

![UML CLASS Модуль](http://www.plantuml.com/plantuml/png/ZPB1IiD054NtynMFxli7Bchz2DSn6Mneqf6P51SgQ1KL5BfnATM5Mo6LZ8PKqr-uyqS-9eHIBBKKIjxDkU_U1-cPBD3PE4s46SQZaq07AOL9O0oTaUW7uV1Og_4eEb29qdGuY3D9ObzhTTee_OGH1fMEf5wJBaW8FAD6uQwnS8-qTzxjKWVlgDmbSlpmBtTJSZUeMVX6tjd8ly2wEoOdVtdQP5YJ-77kq-Picg12oQP_aNRJZ3Nhhh3q5ImNA65f1Ri7mfB74WlUyjaGRieHMyzirx-r2g5WokB39rICYArtjmjUaVjs9V_dJRiTdJDtwzlojJiwdb23PtVlcrh25qSMgzX174bAPNeajQ5c2cCT9fBQLzb0HKRqv2ZYh-qN)

