# Разработка моделей бизнес-процессов

**ПИ25-3** · Лабораторные работы за первый семестр

В работах №1–6 рассматривается доставка бургеров от выбора блюда до вручения заказа. №7 посвящена закупке курса для сотрудника. В №8 проверяются пять сценариев доставки, включая задержку назначения курьера.

[Задачи](https://github.com/leonmel666/zadanie_2026_pi25-3/issues) · [Проекты](https://github.com/leonmel666/zadanie_2026_pi25-3/projects) · [Pull Requests](https://github.com/leonmel666/zadanie_2026_pi25-3/pulls)

Ветка `main` содержит исходные материалы курса. Ссылки в таблице ведут к решениям в отдельных ветках.

| № | Тема | Материалы |
| --- | --- | --- |
| 01 | Требования к работе курьера | [Бизнес-требования](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_01/01-biznes-process/assignments/assignment_01/requirements.md) |
| 02 | Канбан-доска | [Карточки и статусы](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_02/01-biznes-process/assignments/assignment_02/kanban.md) |
| 03 | Путь клиента | [Карта пути Анны](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_03/02-inzhiniring-i-reinzhiniring/assignments/assignment_03/cjm.md) · [Эмоции](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_03/02-inzhiniring-i-reinzhiniring/assignments/assignment_03/emotion_curve.svg) |
| 04 | Варианты использования | [Акторы и статусы](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_04/02-inzhiniring-i-reinzhiniring/assignments/assignment_04/use_case.md) · [PlantUML](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_04/02-inzhiniring-i-reinzhiniring/assignments/assignment_04/use_case.puml) |
| 05 | Как исполняется заказ · AS-IS | [Контекст IDEF0](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_05/03-metodologii-i-notacii/assignments/assignment_05/context.md) · [BPMN](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_05/03-metodologii-i-notacii/assignments/assignment_05/process.bpmn) |
| 06 | Целевой процесс · TO-BE | [BPMN](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_06/03-metodologii-i-notacii/assignments/assignment_06/process.bpmn) |
| 07 | Закупка курса для сотрудника | [Описание](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_07/04-ispolnyaemye-processy/assignments/assignment_07/task.md#решение-закупка-курса-для-сотрудника) · [Схема](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_07/04-ispolnyaemye-processy/assignments/assignment_07/process.png) · [BPMN](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_07/04-ispolnyaemye-processy/assignments/assignment_07/process.bpmn) |
| 08 | Проверка целевого процесса | [Тест-кейсы и вывод](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_08/04-ispolnyaemye-processy/assignments/assignment_08/test_cases.md) |

## Как читать модели

Файлы `.bpmn` открываются в редакторе BPMN 2.0. Для `.puml` нужен PlantUML. В модели TO-BE таймер срабатывает только при длительной готовке. В TC-05 показано, что происходит, когда готовка заканчивается вовремя, а назначение курьера затягивается.

В задании №2 сохранено исходное условие курса. Для этой версии проекта ведение задач адаптировано под GitHub Issues и GitHub Projects.

[Исходный README курса](COURSE.md)
