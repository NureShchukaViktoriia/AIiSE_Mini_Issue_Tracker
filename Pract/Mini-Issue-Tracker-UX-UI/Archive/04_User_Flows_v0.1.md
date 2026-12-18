# Mini Issue Tracker — G2, v0.1
16.12.2026 | Чернетка, не затверджено. S1 = SD_Spec.docx; IP = 01_Input_Pack_v1.0.md; DL = 02_Decision_Log_v1.0.md; M = методика §7–8. Джерела повторно відкрито. SOURCE — вимоги S1; DERIVED — висновки; APPROVED — D-01–13; PROPOSED — нові рішення нижче. A = усі автентифіковані члени команди; L = Team Lead; E = поточний assignee (не роль). Контексти MM−, MM+, TL−, TL+ визначаються для конкретної issue. S-02-C зберігає активну вкладку; C(All) означає відсутність усіх issues, C(Important) — відсутність відповідних issues. Q-07 PARTIALLY RESOLVED; R-01 OPEN. US-09 Deferred, SR-10/11 Future.
## Transition Table
T-ID локальні, не Test ID. Pending/validation/error — стани компонента, не сторінки. Усі результати симульовані за D-08.

| T-ID | From | Actor | Trigger | Preconditions | To | Visible result | Requirement/D-ID |
|---|---|---|---|---|---|---|---|
| T-01 | Старт (не S-01 click) | A | Початок демонстрації | Вже автентифікований; є issues | S-02-A | All, актуальні поля | BR-01; AC-02.1/2; D-02/08 |
| T-02 | Старт або S-02-A | A | Показ All | Немає issues | S-02-C(All) | Порожній список | AC-02.5; D-02 |
| T-03 | S-02-A/B/C | A | Important | Є відповідні issues | S-02-B | Лише High/Critical non-Closed | AC-08.1–4; BR-09, BR-09 1.; D-01 |
| T-04 | S-02-A/B/C | A | Important | Немає відповідних issues | S-02-C(Important) | Порожній Important | US-08; D-15 PROPOSED |
| T-05 | S-02-B/C | A | All | Є issues | S-02-A | Усі issues | AC-02.1/2; D-01 |
| T-06 | S-02-B/C | A | All | Немає issues | S-02-C(All) | Порожній All | AC-02.5; D-01 |
| T-07 | S-02-A/B/C | A | Create Issue | Автентифікований | M-01 | Порожні Title/Description; збережено origin tab | BR-02; AC-01.1; D-01; D-15 для B/C |
| T-08 | M-01 | A | Create | Title порожній/пробіли | M-01 (validation) | Title required; якщо Description теж порожній — обидві помилки; без issue | AC-01.2/3; D-12 |
| T-09 | M-01 | A | Create | Title непорожній, Description порожній/пробіли | M-01 (validation) | Description required; без issue | AC-01.3; D-12 |
| T-10 | M-01 | A | Cancel | Будь-який стан modal | Попередній S-02-A/B/C | Без нової issue | M §7–8; D-14 PROPOSED |
| T-11 | M-01 | A | Create | Обидва поля непорожні | S-03 нової issue | ID, Title, Description, Open, Not Set, author=current user, created_at, assignee відсутній | AC-01.1–5, AC-07.1; D-03/04/08/12; D-14 PROPOSED |
| T-12 | S-02-A/B | A | Вибір issue | Рядок існує | S-03 того самого ID | Усі поля деталей, поточний status | AC-02.3/4; AC-05.2 |
| T-13 | S-03 | A | Back | Відома origin tab | S-02-A/B або C відповідної вкладки | Актуальні дані; Closed/Low/Normal/Not Set не в Important | D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important) |
| T-14 | S-03 | L | Вибір assignee | Кандидат один із трьох, включно собою | S-03 pending | Поточний assignee і права не змінено | US-03 п.1–3; D-06/09 |
| T-15 | S-03 | L | Apply assignee | Валідний pending; assignee відсутній | S-03 | Призначено кандидата; права status перераховано | US-03 п.1–4; D-04/06/09 |
| T-16 | S-03 | L | Apply assignee | Інший валідний кандидат; assignee існує | S-03 | Новий assignee; старий втрачає право status, новий отримує за BR-08.1; status/priority незмінні | US-03 п.1–4; BR-08; AC-07.4; D-04/06/09/10 |
| T-17 | S-03 | L | Вибір priority | Low/Normal/High/Critical | S-03 pending | Поточний priority незмінний | AC-04.1/2; D-03/06/13 |
| T-18 | S-03 | L | Apply priority | Валідний pending; Not Set | S-03 | Встановлений priority; актуальна належність Important | AC-04.1/2; BR-09; D-03/06/13 |
| T-19 | S-03 | L | Apply priority | Інший валідний рівень; priority встановлено | S-03 | Змінений priority; актуальна належність Important | AC-04.1/2; BR-09; D-03/06/13 |
| T-20 | S-03 | E | Вибір status | Дозволений наступний status за BR-08.1 | S-03 pending | Поточний status незмінний | BR-08/08.1; AC-07.2/4/5; D-06 |
| T-21 | S-03 | E | Apply status | Поточний Open; pending In Progress; E актуальний | S-03 | Status = In Progress; актуальна належність Important; наступний перегляд показує новий status | BR-08/08.1; AC-07.2/3/4/5; D-06/08 |
| T-22 | S-03 | E | Apply status | Поточний In Progress; pending Resolved; E актуальний | S-03 | Status = Resolved; актуальна належність Important; наступний перегляд показує новий status | BR-08/08.1; AC-07.2/3/4/5; D-06/08 |
| T-23 | S-03 | E | Apply status | Поточний Resolved; pending Closed; E актуальний | S-03 | Status = Closed; актуальна належність Important; наступний перегляд показує новий status | BR-08/08.1; AC-07.2/3/4/5; D-06/08 |
| T-24 | S-03 | E | Apply status | Поточний Resolved; pending In Progress; E актуальний | S-03 | Status = In Progress; актуальна належність Important; наступний перегляд показує новий status | BR-08/08.1; AC-07.2/3/4/5; D-06/08 |
| T-25 | S-03 | A | Add Comment | Непорожній текст; симульований успіх | S-03 | Новий comment: текст, author, date/time | AC-06.1–4; D-08/12 |
| T-26 | S-03 | A | Add Comment | Непорожній текст; симульована помилка | S-03 error | Помилка; нового запису немає; введений текст збережено | AC-06.5; D-11 |
| T-27 | S-03 | A | Add Comment | Порожній текст або лише пробіли | S-03 validation | Не створено comment; валідація | AC-06.1; D-12 |
| T-28 | S-03 | Team Member | Спроба Assign/Priority | Немає права | — (без переходу) | Controls disabled; дані незмінні | US-03 п.3; AC-04.2; D-05/13 |
| T-29 | S-03 | A non-assignee | Спроба status | Не поточний E, включно TL− або unassigned | — (без переходу) | Disabled; дані незмінні | AC-07.4; BR-08; D-05 |
| T-30 | S-03 | E | Спроба status | Closed або недопустимий/той самий status | — (без переходу) | Немає виконуваної зміни; дані незмінні | BR-08.1; AC-07.5; D-06 |

## User Flows

### UF-01 — Старт/перегляд
- Передумови: A, вже authenticated; є issues.
- Дії: T-01 → T-12 → T-13.
- Очікуваний результат: S-02-A → S-03 → попередня вкладка; ID збігається.
- Source/D-ID: BR-01; AC-02.1/2; D-02/08; AC-02.3/4; AC-05.2; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important).

### UF-02 — Порожній список
- Передумови: A; немає issues.
- Дії: T-02 → T-07.
- Очікуваний результат: S-02-C(All) → M-01; немає рядків.
- Source/D-ID: AC-02.5; D-02; BR-02; AC-01.1; D-01; D-15 для B/C.

### UF-03 — Important та All
- Передумови: A; змішані priorities/statuses.
- Дії: T-03 → T-12 → T-13 → T-05.
- Очікуваний результат: S-02-B → S-03 → B/C(Important) → All; High+Resolved включено, Critical+Closed виключено.
- Source/D-ID: AC-08.1–4; BR-09, BR-09 1.; D-01; AC-02.3/4; AC-05.2; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important); AC-02.1/2; D-01.

### UF-04 — Important empty
- Передумови: A; немає збігів.
- Дії: T-04 → T-05 або T-06.
- Очікуваний результат: C(Important) → A або C(All); D-15 pending.
- Source/D-ID: US-08; D-15 PROPOSED; AC-02.1/2; D-01; AC-02.5; D-01.

### UF-05 — Create success
- Передумови: A; Title/Description валідні.
- Дії: T-07 → T-11 → T-13.
- Очікуваний результат: M-01 → S-03 нової issue → origin tab; нова Not Set не входить Important.
- Source/D-ID: BR-02; AC-01.1; D-01; D-15 для B/C; AC-01.1–5, AC-07.1; D-03/04/08/12; D-14 PROPOSED; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important).

### UF-06 — Create validation
- Передумови: A; Title/Description порожні або пробіли.
- Дії: T-07 → T-08 або T-09 → виправити поля → T-11.
- Очікуваний результат: M-01 validation; без issue до успіху.
- Source/D-ID: BR-02; AC-01.1; D-01; D-15 для B/C; AC-01.2/3; D-12; AC-01.3; D-12; AC-01.1–5, AC-07.1; D-03/04/08/12; D-14 PROPOSED.

### UF-07 — Cancel
- Передумови: A; modal default або validation.
- Дії: T-07 → T-10 (або T-08 → T-10).
- Очікуваний результат: Попередній list state, без issue.
- Source/D-ID: BR-02; AC-01.1; D-01; D-15 для B/C; M §7–8; D-14 PROPOSED; AC-01.2/3; D-12.

### UF-08 — Assign/self-assign
- Передумови: TL−; issue unassigned; кандидат будь-хто з трьох.
- Дії: T-12 → T-14 → T-15.
- Очікуваний результат: S-03; pending не змінює даних; self-assign робить TL+.
- Source/D-ID: AC-02.3/4; AC-05.2; US-03 п.1–3; D-06/09; US-03 п.1–4; D-04/06/09.

### UF-09 — Reassign
- Передумови: TL+ або TL−; існує assignee.
- Дії: T-14 → T-16.
- Очікуваний результат: S-03; попередній E втрачає право; новий отримує; status/priority незмінні; self-assign можливий.
- Source/D-ID: US-03 п.1–3; D-06/09; US-03 п.1–4; BR-08; AC-07.4; D-04/06/09/10.

### UF-10 — Set/change priority
- Передумови: TL− або TL+; Not Set або встановлений рівень.
- Дії: T-17 → T-18 або T-19 → T-13.
- Очікуваний результат: S-03; до Apply незмінно; після Back актуальна вкладка.
- Source/D-ID: AC-04.1/2; D-03/06/13; AC-04.1/2; BR-09; D-03/06/13; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important).

### UF-11 — Open → In Progress
- Передумови: MM+ або TL+; Open.
- Дії: T-20 → T-21 → T-13 → T-12.
- Очікуваний результат: S-03 In Progress; повторний перегляд того самого ID показує новий status.
- Source/D-ID: BR-08/08.1; AC-07.2/4/5; D-06; BR-08/08.1; AC-07.2/3/4/5; D-06/08; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important); AC-02.3/4; AC-05.2.

### UF-12 — In Progress → Resolved
- Передумови: MM+ або TL+; In Progress.
- Дії: T-20 → T-22.
- Очікуваний результат: S-03 Resolved; High/Critical залишаються Important.
- Source/D-ID: BR-08/08.1; AC-07.2/4/5; D-06; BR-08/08.1; AC-07.2/3/4/5; D-06/08.

### UF-13 — Resolved → Closed
- Передумови: MM+ або TL+; Resolved.
- Дії: T-20 → T-23 → T-13.
- Очікуваний результат: S-03 Closed; Important більше не містить issue; повторний перегляд через All.
- Source/D-ID: BR-08/08.1; AC-07.2/4/5; D-06; BR-08/08.1; AC-07.2/3/4/5; D-06/08; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important).

### UF-14 — Resolved → In Progress
- Передумови: MM+ або TL+; Resolved.
- Дії: T-20 → T-24.
- Очікуваний результат: S-03 In Progress; не нова issue.
- Source/D-ID: BR-08/08.1; AC-07.2/4/5; D-06; BR-08/08.1; AC-07.2/3/4/5; D-06/08.

### UF-15 — Comment success
- Передумови: Усі 4 контексти; також Closed; непорожній текст.
- Дії: T-25.
- Очікуваний результат: S-03; новий текст/author/time.
- Source/D-ID: AC-06.1–4; D-08/12.

### UF-16 — Comment error/retry
- Передумови: Усі 4 контексти; непорожній текст.
- Дії: T-26 → повторний T-25 (якщо успіх).
- Очікуваний результат: S-03 error; запис не створено, текст збережено; повторна спроба звичайною дією Add Comment.
- Source/D-ID: AC-06.5; D-11; AC-06.1–4; D-08/12.

### UF-17 — Comment validation
- Передумови: Усі 4 контексти; порожній або пробіли.
- Дії: T-27.
- Очікуваний результат: S-03 validation; без запису.
- Source/D-ID: AC-06.1; D-12.

### UF-18 — Заборонені дії
- Передумови: MM−/MM+ для assign/priority; MM−/TL− для status; E з Closed або invalid status.
- Дії: T-28 / T-29 / T-30.
- Очікуваний результат: Без переходу і змін; Closed не забороняє T-25 або T-17→T-19 для L.
- Source/D-ID: US-03 п.3; AC-04.2; D-05/13; AC-07.4; BR-08; D-05; BR-08.1; AC-07.5; D-06.

## Попереднє покриття (не повна Traceability Matrix)
| US | AC (кількість) | Маршрути/поверхні | Стан плану |
|---|---|---|---|
| US-01 | AC-01.1–5 (5) | M-01, T-07–11 | Є; success/Cancel D-14 pending |
| US-02 | AC-02.1–5 (5) | S-02/S-03, T-01–06,12–13 | Є |
| US-03 | вихідні п.1–4 (4) | T-14–16,28 | Є |
| US-04 | AC-04.1–2 (2) | T-17–19,28 | Є |
| US-05 | AC-05.1–3 (3) | S-02/S-03, T-12/13,21–24 | Є |
| US-06 | AC-06.1–5 (5) | T-25–27 | Є |
| US-07 | AC-07.1–5 (5) | T-11,20–24,29–30 | Є |
| US-08 | AC-08.1–4 (4) | T-03/04/13,18/19,21–24 | Є |

33/33 критеріїв мають текстове представлення; немає виявленого AC без маршруту. На G3 деталізувати AC-01.1–3 (controls/validation), AC-01.4/5 (автоматичні поля), AC-02.1–5 (поля, empty, entry), US-03 п.1–4 (кандидати, enabled, Apply), AC-04.1/2 (options/rights), AC-05.1–3 (відображення), AC-06.1–5 (validation, author/time, error), AC-07.1–5 (матриця переходів, повторний перегляд, права), AC-08.1–4 (приклади predicate). Реальні auth, ID uniqueness, persistence AC-01.4/06.2–4/07.3, server permissions та NFR не доведені. Не ставити PASS майбутнім тестам.

## Перевірка логіки
- DERIVED BR-08.1: рівно чотири дозволені зміни; Closed не має вихідних, current status не перехід. MM− і TL− не змінюють status; MM+/TL+ лише за дозволеним переходом. Без assignee ніхто не змінює status. L призначає та змінює priority незалежно від assignee; A переглядає/створює/коментує. Closed не створює глобальної заборони.
- APPROVED D-01–13: D-01 tabs/modal; D-02 старт без login; D-03 Not Set без reset; D-04 T-15/16; D-05 T-28/29; D-06 T-14–24; D-07 T-13; D-08 симуляція; D-09 T-14–16; D-10 немає unassign; D-11 T-26; D-12 T-08/09/27; D-13 T-17–19/28.
- DERIVED BR-09, BR-09 1., AC-08.1–4: Important = priority ∈ {High,Critical} AND status != Closed. High+Resolved так, Critical+Closed ні, Not Set ні. Back не повертає застарілий список.
- Усі To — визначені surfaces/states або відсутність переходу. S-01 та REF-01 не мають клікабельних маршрутів. Cancel без створення; Apply не навігує. Q-07 PARTIALLY RESOLVED: інші помилки не задані; R-01 OPEN: спосіб authentication не заданий. D-14/15 PROPOSED, не внесені до погодженого DL.
- Не додавати search, bulk actions, delete issue. Не створено код, макети, Screen Contracts, Traceability Matrix чи Figma-файл.

## Єдиний накопичувальний журнал — продовження
Історичні AI-001–004, VER-001–014, CHANGE-001–003 залишаються у погоджених IP/DL; відтепер цей розділ є єдиним місцем нових записів G2, без дублювання старих. Наступний етап має перенести/продовжити цей журнал, а не створювати паралельний.
- AI-005 | 16.12.2026 | GPT-6.2 | G2 | Вхід S1, M §7–8, IP/DL v1.0, запит студента | Вихід 03/04 v0.1 | Погодження очікується.
- VER-015 | Звірено S1 BR/AC, IP та DL; 8 US/33 AC мають текстове представлення, US-03 без нових AC-ID.
- VER-016 | Перевірено 30 рядків переходів, 18 flows, 4 дозволені status transitions, 4 контексти; логічна перевірка плану, не тест прототипу.
- VER-017 | D-01–13 зіставлено з маршрутами; D-14/15 залишено PROPOSED; Q-07/R-01 збережено. Готовність умовна до погодження плану.
- CHANGE-004 | Створено 03_Screen_Map_v0.1.md та 04_User_Flows_v0.1.md; IP/DL не редаговано; додано планові D-14/15, не погоджено.
- Defect Log | Підтверджених дефектів джерел не встановлено; нові рішення не є виправленнями дефектів.

## Висновок
План достатній для студентської перевірки перед G3; D-14/15 потребують явного погодження. G3 не розпочато.
