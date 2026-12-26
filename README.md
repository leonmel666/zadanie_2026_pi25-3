# Разработка моделей бизнес-процессов

**ПИ25-3** · Лабораторные работы за первый семестр

В основе работ №1, 3–6 и 8 лежит один процесс — доставка бургеров. В работе №2 собраны задачи на канбан-доске, а в №7 смоделирована закупка курса для сотрудника.

[Задачи](https://github.com/leonmel666/zadanie_2026_pi25-3/issues) · [Канбан-доска](https://github.com/leonmel666/zadanie_2026_pi25-3/issues/2) · [Pull Requests](https://github.com/leonmel666/zadanie_2026_pi25-3/pulls)

В `main` лежат материалы курса. Для каждой работы есть отдельная ветка с решением. В последнем столбце видны изменения относительно исходного задания.

| Задача | Тема | Решение | Изменения |
| --- | --- | --- | --- |
| [№1](https://github.com/leonmel666/zadanie_2026_pi25-3/issues/1) | Требования к работе курьера | [Бизнес-требования](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_01/01-biznes-process/assignments/assignment_01/requirements.md) | [PR 9](https://github.com/leonmel666/zadanie_2026_pi25-3/pull/9) |
| [№2](https://github.com/leonmel666/zadanie_2026_pi25-3/issues/2) | Канбан-доска | [Карточки и статусы](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_02/01-biznes-process/assignments/assignment_02/kanban.md) | [PR 10](https://github.com/leonmel666/zadanie_2026_pi25-3/pull/10) |
| [№3](https://github.com/leonmel666/zadanie_2026_pi25-3/issues/3) | Путь клиента | [Карта пути Анны](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_03/02-inzhiniring-i-reinzhiniring/assignments/assignment_03/cjm.md) · [Эмоции](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_03/02-inzhiniring-i-reinzhiniring/assignments/assignment_03/emotion_curve.svg) | [PR 11](https://github.com/leonmel666/zadanie_2026_pi25-3/pull/11) |
| [№4](https://github.com/leonmel666/zadanie_2026_pi25-3/issues/4) | Варианты использования | [Акторы и статусы](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_04/02-inzhiniring-i-reinzhiniring/assignments/assignment_04/use_case.md) · [PlantUML](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_04/02-inzhiniring-i-reinzhiniring/assignments/assignment_04/use_case.puml) | [PR 12](https://github.com/leonmel666/zadanie_2026_pi25-3/pull/12) |
| [№5](https://github.com/leonmel666/zadanie_2026_pi25-3/issues/5) | Как исполняется заказ · AS-IS | [Контекст IDEF0](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_05/03-metodologii-i-notacii/assignments/assignment_05/context.md) · [BPMN](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_05/03-metodologii-i-notacii/assignments/assignment_05/process.bpmn) | [PR 13](https://github.com/leonmel666/zadanie_2026_pi25-3/pull/13) |
| [№6](https://github.com/leonmel666/zadanie_2026_pi25-3/issues/6) | Целевой процесс · TO-BE | [BPMN](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_06/03-metodologii-i-notacii/assignments/assignment_06/process.bpmn) | [PR 14](https://github.com/leonmel666/zadanie_2026_pi25-3/pull/14) |
| [№7](https://github.com/leonmel666/zadanie_2026_pi25-3/issues/7) | Закупка курса для сотрудника | [Описание](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_07/04-ispolnyaemye-processy/assignments/assignment_07/task.md#решение-закупка-курса-для-сотрудника) · [Схема](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_07/04-ispolnyaemye-processy/assignments/assignment_07/process.png) · [BPMN](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_07/04-ispolnyaemye-processy/assignments/assignment_07/process.bpmn) | [PR 15](https://github.com/leonmel666/zadanie_2026_pi25-3/pull/15) |
| [№8](https://github.com/leonmel666/zadanie_2026_pi25-3/issues/8) | Проверка целевого процесса | [Тест-кейсы и вывод](https://github.com/leonmel666/zadanie_2026_pi25-3/blob/assignment_08/04-ispolnyaemye-processy/assignments/assignment_08/test_cases.md) | [PR 16](https://github.com/leonmel666/zadanie_2026_pi25-3/pull/16) |

## Результат проверки доставки

Из пяти сценариев четыре прошли проверку. В TC-05 бургер готов на 10-й минуте, а курьера назначают только на 25-й. На 20-й минуте администратор всё ещё не получил уведомление о задержке. Таймер отключился, как только бургер был готов. По требованию FE-6 время нужно отсчитывать от последнего изменения статуса заказа.

[Исходное описание курса](COURSE.md)
