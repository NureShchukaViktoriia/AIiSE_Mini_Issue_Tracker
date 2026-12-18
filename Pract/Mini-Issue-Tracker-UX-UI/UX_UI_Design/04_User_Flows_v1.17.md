# Mini Issue Tracker — User Flows v1.17 — BLOCK A/B/C/D APPROVED
18.12.2026 | UX/UI Plan APPROVED — контроль B PASSED BY STUDENT. Адміністративна версія; попередній текст нижче збережено як історичний baseline. Актуальний статус і комплект визначаються останнім відповідним записом накопичувального журналу; попередні записи є історичними.
16.12.2026 | Погоджено студентом 16.12.2026 за умови внесених уточнень; контроль B не проходився. S1 = SD_Spec.docx; IP = 01_Input_Pack_v1.3.md; DL = 02_Decision_Log_v1.3.md; M = методика §7–8. Джерела повторно відкрито. SOURCE — вимоги S1; DERIVED — висновки; APPROVED — D-01–17. A = усі автентифіковані члени команди; L = Team Lead; E = поточний assignee (не роль). Контексти MM−, MM+, TL−, TL+ визначаються для конкретної issue. S-02-C зберігає активну вкладку; C(All) означає відсутність усіх issues, C(Important) — відсутність відповідних issues. Q-07 PARTIALLY RESOLVED; R-01 OPEN. US-09 Deferred, SR-10/11 Future.
## Transition Table
T-ID локальні, не Test ID. Pending/validation/error — стани компонента, не сторінки. Усі результати симульовані за D-08.

| T-ID | From | Actor | Trigger | Preconditions | To | Visible result | Requirement/D-ID |
|---|---|---|---|---|---|---|---|
| T-01 | Старт (не S-01 click) | A | Початок демонстрації | Вже автентифікований; є issues | S-02-A | All, актуальні поля | BR-01; AC-02.1/2; D-02/08 |
| T-02 | Старт | A | Показ All | Немає issues | S-02-C(All) | No issues yet. | AC-02.5; D-02 |
| T-03 | S-02-A | A | Important | Є Important issues | S-02-B | Лише High/Critical non-Closed | AC-08.1–4; BR-09, BR-09 1.; D-01 |
| T-04 | S-02-A або S-02-C(All) | A | Important | Немає Important issues; A має issues, C(All) не має | S-02-C(Important) | No important issues. | US-08; D-15 APPROVED |
| T-05 | S-02-B або S-02-C(Important) | A | All | Є issues | S-02-A | Усі issues | AC-02.1/2; D-01 |
| T-06 | S-02-C(Important) | A | All | Немає issues | S-02-C(All) | No issues yet. | AC-02.5; D-01 |
| T-07 | S-02-A/B/C | A | Create Issue | Автентифікований | M-01 | Порожні Title/Description; збережено origin tab | BR-02; AC-01.1; D-01; D-15 для B/C |
| T-08 | M-01 | A | Create | Title порожній/пробіли | M-01 (validation) | Title is required; якщо Description теж порожній — обидві помилки; без issue | AC-01.2/3; D-12 |
| T-09 | M-01 | A | Create | Title непорожній, Description порожній/пробіли | M-01 (validation) | Description is required; без issue | AC-01.3; D-12 |
| T-10 | M-01 | A | Cancel | Будь-який стан modal | Попередній S-02-A/B/C | Без нової issue | M §7–8; D-14 APPROVED |
| T-11 | M-01 | A | Create | Обидва поля непорожні | S-03 нової issue | ID, Title, Description, Open, Not Set, author=current user, created_at, assignee відсутній | AC-01.1–5, AC-07.1; D-03/04/08/12; D-14 APPROVED |
| T-12 | S-02-A/B | A | Вибір issue | Рядок існує | S-03 того самого ID | Усі поля деталей, поточний status | AC-02.3/4; AC-05.2 |
| T-13 | S-03 | A | Back | Відома origin tab | S-02-A/B або C відповідної вкладки | Актуальні дані; discard pending/comment draft без autosave/dialog (D-17); Closed/Low/Normal/Not Set не в Important; успішно застосовані зміни збережено | D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important); D-17 |
| T-14 | S-03 | L | Вибір assignee | Кандидат один із трьох, включно собою | S-03 pending | Поточний assignee і права не змінено | US-03 п.1–3; D-06/09 |
| T-15 | S-03 | L | Apply assignee | Валідний pending; assignee відсутній | S-03 | Призначено кандидата; права status перераховано; лише відповідний current змінено; власний pending очищено, інші pending не застосовано; права актуальні | US-03 п.1–4; D-04/06/09; D-16 |
| T-16 | S-03 | L | Apply assignee | Інший валідний кандидат; assignee існує | S-03 | Новий assignee; старий втрачає право status, новий отримує за BR-08.1; status/priority незмінні; лише відповідний current змінено; власний pending очищено, інші pending не застосовано; права актуальні | US-03 п.1–4; BR-08; AC-07.4; D-04/06/09/10; D-16 |
| T-17 | S-03 | L | Вибір priority | Low/Normal/High/Critical | S-03 pending | Поточний priority незмінний | AC-04.1/2; D-03/06/13 |
| T-18 | S-03 | L | Apply priority | Валідний pending; Not Set | S-03 | Встановлений priority; актуальна належність Important; лише відповідний current змінено; власний pending очищено, інші pending не застосовано; права актуальні | AC-04.1/2; BR-09; D-03/06/13; D-16 |
| T-19 | S-03 | L | Apply priority | Інший валідний рівень; priority встановлено | S-03 | Змінений priority; актуальна належність Important; лише відповідний current змінено; власний pending очищено, інші pending не застосовано; права актуальні | AC-04.1/2; BR-09; D-03/06/13; D-16 |
| T-20 | S-03 | E | Вибір status | Дозволений наступний status за BR-08.1 | S-03 pending | Поточний status незмінний | BR-08/08.1; AC-07.2/4/5; D-06 |
| T-21 | S-03 | E | Apply status | Поточний Open; pending In Progress; E актуальний | S-03 | Status = In Progress; актуальна належність Important; наступний перегляд показує новий status; лише відповідний current змінено; власний pending очищено, інші pending не застосовано; права актуальні | BR-08/08.1; AC-07.2/3/4/5; D-06/08; D-16 |
| T-22 | S-03 | E | Apply status | Поточний In Progress; pending Resolved; E актуальний | S-03 | Status = Resolved; актуальна належність Important; наступний перегляд показує новий status; лише відповідний current змінено; власний pending очищено, інші pending не застосовано; права актуальні | BR-08/08.1; AC-07.2/3/4/5; D-06/08; D-16 |
| T-23 | S-03 | E | Apply status | Поточний Resolved; pending Closed; E актуальний | S-03 | Status = Closed; актуальна належність Important; наступний перегляд показує новий status; лише відповідний current змінено; власний pending очищено, інші pending не застосовано; права актуальні | BR-08/08.1; AC-07.2/3/4/5; D-06/08; D-16 |
| T-24 | S-03 | E | Apply status | Поточний Resolved; pending In Progress; E актуальний | S-03 | Status = In Progress; актуальна належність Important; наступний перегляд показує новий status; лише відповідний current змінено; власний pending очищено, інші pending не застосовано; права актуальні | BR-08/08.1; AC-07.2/3/4/5; D-06/08; D-16 |
| T-25 | S-03 | A | Add Comment | Непорожній текст; симульований успіх | S-03 | Новий comment: текст, author, date/time; comment input очищено (D-16) | AC-06.1–4; D-08/12 |
| T-26 | S-03 | A | Add Comment | Непорожній текст; симульована помилка | S-03 error | Помилка; нового запису немає; введений текст збережено; Could not save comment. Please try again.; текст збережено лише до виходу із S-03 (D-17) | AC-06.5; D-11 |
| T-27 | S-03 | A | Add Comment | Порожній текст або лише пробіли | S-03 validation | Не створено comment; валідація; Comment is required. | AC-06.1; D-12 |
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
- Передумови: A; початковий S-02-A; існує щонайменше одна issue за Important predicate; дані не змінюються протягом перегляду.
- Дії: T-03 → T-12 → T-13 → T-05.
- Очікуваний результат: S-02-B → S-03 → S-02-B (той самий склад) → S-02-A; High+Resolved включено, Critical+Closed виключено.
- Source/D-ID: AC-08.1–4; BR-09, BR-09 1.; D-01; AC-02.3/4; AC-05.2; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important); AC-02.1/2; D-01.

### UF-04 — Important empty
- Передумови: A; початкова вкладка All: S-02-A якщо є issues або S-02-C(All) якщо немає; немає збігів; T-05 якщо є issues, T-06 якщо немає.
- Дії: T-04 → T-05 або T-06.
- Очікуваний результат: C(Important) → A або C(All); D-15 APPROVED.
- Source/D-ID: US-08; D-15 APPROVED; AC-02.1/2; D-01; AC-02.5; D-01.

### UF-05 — Create success
- Передумови: A; початковий S-02-A/B/C; після T-07 введено валідні Title/Description.
- Дії: T-07 → T-11 → T-13.
- Очікуваний результат: M-01 → S-03 нової issue → origin tab; нова Not Set не входить Important.
- Source/D-ID: BR-02; AC-01.1; D-01; D-15 для B/C; AC-01.1–5, AC-07.1; D-03/04/08/12; D-14 APPROVED; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important).

### UF-06 — Create validation
- Передумови: A; початковий S-02-A/B/C; для T-08 Title порожній/пробіли, для T-09 Title непорожній та Description порожній/пробіли.
- Дії: T-07 → T-08 або T-09 → виправити поля → T-11.
- Очікуваний результат: M-01 validation; без issue до успіху.
- Source/D-ID: BR-02; AC-01.1; D-01; D-15 для B/C; AC-01.2/3; D-12; AC-01.3; D-12; AC-01.1–5, AC-07.1; D-03/04/08/12; D-14 APPROVED.

### UF-07 — Cancel
- Передумови: A; початковий S-02-A/B/C; для T-08 Title порожній, для T-09 Title непорожній та Description порожній.
- Дії: T-07 → T-10; або T-07 → T-08 → T-10; або T-07 → T-09 → T-10.
- Очікуваний результат: У кожній гілці попередній list state, без створення issue.
- Source/D-ID: BR-02; AC-01.1; D-01; D-15 для B/C; M §7–8; D-14 APPROVED; AC-01.2/3; D-12.

### UF-08 — Assign/self-assign
- Передумови: TL−; S-02-A/B із доступним рядком; issue unassigned; кандидат будь-хто з трьох.
- Дії: T-12 → T-14 → T-15.
- Очікуваний результат: S-03; pending не змінює даних; self-assign робить TL+.
- Source/D-ID: AC-02.3/4; AC-05.2; US-03 п.1–3; D-06/09; US-03 п.1–4; D-04/06/09.

### UF-09 — Reassign
- Передумови: TL+ або TL−; S-03; існує assignee; обрано іншого кандидата.
- Дії: T-14 → T-16.
- Очікуваний результат: S-03; попередній E втрачає право; новий отримує; status/priority незмінні; self-assign можливий.
- Source/D-ID: US-03 п.1–3; D-06/09; US-03 п.1–4; BR-08; AC-07.4; D-04/06/09/10.

### UF-10 — Set/change priority
- Передумови: TL− або TL+; S-03 з відомою origin tab; Not Set для T-18 або встановлений рівень для T-19; обрати інший допустимий рівень.
- Дії: T-17 → T-18 або T-19 → T-13.
- Очікуваний результат: S-03; до Apply незмінно; після Back актуальна вкладка.
- Source/D-ID: AC-04.1/2; D-03/06/13; AC-04.1/2; BR-09; D-03/06/13; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important).

### UF-11 — Open → In Progress
- Передумови: MM+ або TL+; Open; початкова вкладка All (S-02-A), та сама issue доступна для відкриття зі списку All через T-12.
- Дії: T-12 → T-20 → T-21 → T-13 → T-12.
- Очікуваний результат: S-03 In Progress; Back → S-02-A; повторний перегляд того самого ID показує новий status.
- Source/D-ID: BR-08/08.1; AC-07.2/4/5; D-06; BR-08/08.1; AC-07.2/3/4/5; D-06/08; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important); AC-02.3/4; AC-05.2.

### UF-12 — In Progress → Resolved
- Передумови: MM+ або TL+; S-03; In Progress.
- Дії: T-20 → T-22.
- Очікуваний результат: S-03 Resolved; High/Critical залишаються Important.
- Source/D-ID: BR-08/08.1; AC-07.2/4/5; D-06; BR-08/08.1; AC-07.2/3/4/5; D-06/08.

### UF-13 — Resolved → Closed
- Передумови: MM+ або TL+; S-02-B, вибрана issue High або Critical зі status Resolved.
- Дії: T-12 → T-20 → T-23 → T-13 → T-05 → T-12.
- Очікуваний результат: S-03 Closed; Back → S-02-B або S-02-C(Important), якщо інших збігів немає; закрита issue виключена. T-05 → S-02-A (issue існує), T-12 відкриває той самий ID зі Closed.
- Source/D-ID: BR-08/08.1; AC-07.2/4/5; D-06; BR-08/08.1; AC-07.2/3/4/5; D-06/08; D-07; AC-02.2/5, AC-05.3, AC-08.1–4; D-14 для Create; D-15 для C(Important).

### UF-14 — Resolved → In Progress
- Передумови: MM+ або TL+; S-03; Resolved.
- Дії: T-20 → T-24.
- Очікуваний результат: S-03 In Progress; не нова issue.
- Source/D-ID: BR-08/08.1; AC-07.2/4/5; D-06; BR-08/08.1; AC-07.2/3/4/5; D-06/08.

### UF-15 — Comment success
- Передумови: S-03; усі 4 контексти; також Closed; непорожній текст.
- Дії: T-25.
- Очікуваний результат: S-03; новий текст/author/time; input очищено (D-16).
- Source/D-ID: AC-06.1–4; D-08/12.

### UF-16 — Comment error/retry
- Передумови: S-03; усі 4 контексти; непорожній текст.
- Дії: T-26 → повторний T-25 (якщо успіх).
- Очікуваний результат: S-03 error; запис не створено, текст збережено до виходу із S-03; повторна спроба Add Comment; успіх очищає input (D-16/17).
- Source/D-ID: AC-06.5; D-11; AC-06.1–4; D-08/12.

### UF-17 — Comment validation
- Передумови: S-03; усі 4 контексти; порожній або пробіли.
- Дії: T-27.
- Очікуваний результат: S-03 validation; без запису.
- Source/D-ID: AC-06.1; D-12.

### UF-18 — Заборонені дії
- Передумови: S-03; MM−/MM+ для assign/priority; MM−/TL− для status; E з Closed або invalid status.
- Дії: T-28 / T-29 / T-30.
- Очікуваний результат: Без переходу і змін; Closed не забороняє T-25 або T-17→T-18 або T-19 для L за відповідною передумовою.
- Source/D-ID: US-03 п.3; AC-04.2; D-05/13; AC-07.4; BR-08; D-05; BR-08.1; AC-07.5; D-06.

## Історичне покриття G2 (не повна Traceability Matrix)
| US | AC (кількість) | Маршрути/поверхні | Стан плану |
|---|---|---|---|
| US-01 | AC-01.1–5 (5) | M-01, T-07–11 | Є; success/Cancel D-14 APPROVED |
| US-02 | AC-02.1–5 (5) | S-02/S-03, T-01–06,12–13 | Є |
| US-03 | вихідні п.1–4 (4) | T-14–16,28 | Є |
| US-04 | AC-04.1–2 (2) | T-17–19,28 | Є |
| US-05 | AC-05.1–3 (3) | S-02/S-03, T-12/13,21–24 | Є |
| US-06 | AC-06.1–5 (5) | T-25–27 | Є |
| US-07 | AC-07.1–5 (5) | T-11,20–24,29–30 | Є |
| US-08 | AC-08.1–4 (4) | T-03/04/13,18/19,21–24 | Є |

33/33 критеріїв мають текстове представлення; немає виявленого AC без маршруту. Історичний план G2 (виконано у G3): деталізувати AC-01.1–3 (controls/validation), AC-01.4/5 (автоматичні поля), AC-02.1–5 (поля, empty, entry), US-03 п.1–4 (кандидати, enabled, Apply), AC-04.1/2 (options/rights), AC-05.1–3 (відображення), AC-06.1–5 (validation, author/time, error), AC-07.1–5 (матриця переходів, повторний перегляд, права), AC-08.1–4 (приклади predicate). Реальні auth, ID uniqueness, persistence AC-01.4/06.2–4/07.3, server permissions та NFR не доведені. Не ставити PASS майбутнім тестам.

## Історична перевірка логіки G2
- DERIVED BR-08.1: рівно чотири дозволені зміни; Closed не має вихідних, current status не перехід. MM− і TL− не змінюють status; MM+/TL+ лише за дозволеним переходом. Без assignee ніхто не змінює status. L призначає та змінює priority незалежно від assignee; A переглядає/створює/коментує. Closed не створює глобальної заборони.
- APPROVED D-01–15: D-01 tabs/modal; D-02 старт без login; D-03 Not Set без reset; D-04 T-15/16; D-05 T-28/29; D-06 T-14–24; D-07 T-13; D-08 симуляція; D-09 T-14–16; D-10 немає unassign; D-11 T-26; D-12 T-08/09/27; D-13 T-17–19/28; D-14 T-10/11/13; D-15 T-04/07/13.
- DERIVED BR-09, BR-09 1., AC-08.1–4: Important = priority ∈ {High,Critical} AND status != Closed. High+Resolved так, Critical+Closed ні, Not Set ні. Back не повертає застарілий список.
- Усі To — визначені surfaces/states або відсутність переходу. S-01 та REF-01 не мають клікабельних маршрутів. Cancel без створення; Apply не навігує. Q-07 PARTIALLY RESOLVED: інші помилки не задані; R-01 OPEN: спосіб authentication не заданий. D-14/15 APPROVED, внесені до DL v1.1.
- Не додавати search, bulk actions, delete issue. Не створено код, макети, Screen Contracts, Traceability Matrix чи Figma-файл.

## Історична повторна перевірка прав (текстовий план)
| Дія | MM− | MM+ | TL− | TL+ |
|---|---|---|---|---|
| View / Create / Comment | Дозволено | Дозволено | Дозволено | Дозволено |
| Assign / Reassign / Priority | Заборонено | Заборонено | Дозволено | Дозволено |
| Status за BR-08.1 | Заборонено | Дозволено | Заборонено | Дозволено |
| Status із Closed | Заборонено | Заборонено | Заборонено | Заборонено |
| Unassign / Reset priority | Не передбачено | Не передбачено | Не передбачено | Не передбачено |


За незмінних даних: T-03 A→B (є збіги); T-04 A→C(Important) (є issues без збігів) або C(All)→C(Important) (немає issues); T-05 B→A або C(Important)→A (є issues); T-06 C(Important)→C(All) (немає issues). Click активної вкладки без переходу.
UF-08–14: кожний успішний Apply очищає власний pending, інші current незмінні та інші pending не застосовуються; права перераховуються. У всіх UF з T-13 діє D-17: discard усіх pending і comment draft, без autosave/dialog, успішні зміни збережено.
Актуальний комплект G4 (контроль B не проходився): 01_Input_Pack_v1.3.md, 02_Decision_Log_v1.3.md, 03_Screen_Map_v1.1.md, 04_User_Flows_v1.4.md, 05_Screen_Contracts_v1.1.md, 06_Traceability_Matrix_v1.1.md, 07_Test_Scenarios_v1.1.md, 08_Plan_Review_v1.0.md. Єдиний журнал: 04_User_Flows_v1.4.md.
## Єдиний накопичувальний журнал — продовження
Історичні AI-001–004, VER-001–014, CHANGE-001–003 залишаються у погоджених IP/DL; відтепер цей розділ є єдиним місцем нових записів G2, без дублювання старих. Наступний етап має перенести/продовжити цей журнал, а не створювати паралельний.
- AI-005 | 16.12.2026 | GPT-6.2 | G2 | Вхід S1, M §7–8, IP/DL v1.0, запит студента | Вихід 03/04 v0.1 | Погодження очікується.
- VER-015 | Звірено S1 BR/AC, IP та DL; 8 US/33 AC мають текстове представлення, US-03 без нових AC-ID.
- VER-016 | Перевірено 30 рядків переходів, 18 flows, 4 дозволені status transitions, 4 контексти; логічна перевірка плану, не тест прототипу.
- VER-017 | D-01–13 зіставлено з маршрутами; D-14/15 залишено PROPOSED; Q-07/R-01 збережено. Готовність умовна до погодження плану.
- CHANGE-004 | Створено 03_Screen_Map_v0.1.md та 04_User_Flows_v0.1.md; IP/DL не редаговано; додано планові D-14/15, не погоджено.
- Defect Log | Підтверджених дефектів джерел не встановлено; нові рішення не є виправленнями дефектів.

- AI-006 | 16.12.2026 | GPT-6.2 | Фіналізація G2 за явним погодженням студента; D-14/15 APPROVED; вихід 01/02 v1.1, 03/04 v1.0.
- DEF-G2-001 | UF-03: недостатня передумова та необґрунтована гілка empty після перегляду; виправлено.
- DEF-G2-002 | UF-07: неповні гілки Cancel після валідації; виправлено.
- DEF-G2-003 | UF-11: не визначено початкову вкладку для повторного перегляду; виправлено.
- DEF-G2-004 | UF-13: неповний маршрут із Important до повторного перегляду в All; виправлено.
- VER-018 | Повторна звірка текстових маршрутів: 30 T-ID, 18 UF; уточнено передумови гілок; перевірено UF-03/07/11/13, обидва empty contexts, чотири контексти прав. Не тест реалізації.
- VER-019 | SOURCE-блок IP збережено дослівно; 15 погоджених D синхронізовано; Q-07 PARTIALLY RESOLVED, R-01 OPEN; попередні версії незмінні.
- CHANGE-005 | 01/02 v1.1: додано D-14/15, оновлено Q-08/09 та посилання на актуальний журнал.
- CHANGE-006 | 03/04 v1.0: виправлено DEF-G2-001–004, уточнено передумови інших гілок, два empty contexts, текстову таблицю прав та статус погодження. Недоліки належать плану, не S1.

## Історичний висновок G2
G2 погоджено студентом 16.12.2026 за умови внесених уточнень, які виконано. Контроль B не проходився. G3 готовий до початку лише за окремим запитом. Точні повідомлення, contracts, traceability та тестові сценарії — наступні етапи. Q-07 та R-01 залишаються відкритими в зазначених межах.

## Продовження єдиного журналу — G3
- AI-007 | 16.12.2026 | GPT-6.2 | Організаційне відновлення контексту нового чату; студент підтвердив готовність до G3. Не повтор G1/G2.
- AI-008 | 16.12.2026 | GPT-6.2 | G3 | S1, M §9–10, IP/DL v1.1, SM/UF v1.0, запит студента | 05/06/07 v0.1 DRAFT; UF v1.1 редакційна версія.
- CHANGE-007 | UF-03: початковий S-02-A замість S-02-A або S-02-C; UF-11: issue доступна для відкриття замість вже відкритої. Попередня версія незмінна.
- CHANGE-008 | Створено 05_Screen_Contracts_v0.1, 06_Traceability_Matrix_v0.1, 07_Test_Scenarios_v0.1; D-16 PROPOSED у контрактах; D-01–15 незмінні.
- VER-020 | Звірено редакційні заміни; 30 T-ID і 18 UF збережено.
- VER-021 | Перевірено кількість 33 SOURCE AC, 43 UIR, 29 TEST, 17 C-ID; посилання TEST-ID існують. Текстова самоперевірка, не G4.
- VER-022 | Матриці прав, 4 дозволені переходи, 20 комбінацій Important; V/P/I розмежовано; усі майбутні тести NOT RUN.
- D-16 | PROPOSED | Точні labels/повідомлення та локальні pending/input states — див. 05 §PROPOSED. Погодження очікується.
- Q-07 PARTIALLY RESOLVED; R-01 OPEN. Нових Q-ID не створено.

Поточний стан: G3 DRAFT підготовлено, очікується перевірка студента; G4 та контроль B не виконано. Попередній висновок G2 вище історичний.

## Історична фіналізація G3
- AI-009 | 16.12.2026 | GPT-6.2 | Уточнення студента, погодження D-16/17 та фіналізація G3.
- D-16 | APPROVED | студент, 16.12.2026 | Labels і локальні стани згідно 05 v1.0.
- D-17 | APPROVED | студент, 16.12.2026 | T-13 відкидає pending і невідправлений comment без autosave/dialog; успішні зміни залишаються; D-11 діє до виходу.
- DEF-G3-001 | UX-план: загальні V/P/I та об’єднані NFR; деталізовано матрицю, TEST-29–31.
- DEF-G3-002 | UX-план: неповні маршрути TEST-15–19; уточнено рядки списку та повторне відкриття.
- DEF-G3-003 | UX-план: недостатня деталізація локальних Apply та visible data; уточнено TEST-28 і контракти.
- CHANGE-009 | Оновлено 01/02/04 v1.2, 05/06/07 v1.0; D-16/17, T-13, TEST-32, Q-07; попередні версії збережено.
- VER-023 | Текстова звірка 33 AC, 47 UIR, 32 TEST, 17 C-ID; не виконання тестів.
- Q-07 PARTIALLY RESOLVED: Apply, feedback, retry і discard погоджені; інші save errors не визначені. R-01 OPEN.
Актуальні 01/02/04 v1.2, 03 v1.0, 05/06/07 v1.0. Попередні висновки та записи історичні. G3 фіналізовано для G4; контроль B не проходився; усі тести NOT RUN.


## G4 — історичний запис аудиту (v1.3)
- AI-010 | 16.12.2026 | GPT-6.2 | G4 критичний аудит S1, методики §11 та актуальних 01–07; вихід 08_Plan_Review_v0.1.md.
- VER-024 | Повторне відкриття джерел; 33 AC COVERED текстово; програмно перевірено кількість/унікальність ID, явні повні посилання, ідентичність D-таблиць; змістові недоліки наведено в review. Усі тести NOT RUN.
- CHANGE-010 | Створено 08_Plan_Review_v0.1.md та UF v1.3 лише доповненням журналу; погоджені маршрути і попередні записи не змінено.
- DEF-G4-001 | LOW | OPEN | UF header, попереднє покриття, T-02/04/06; SM footer; DL вступ | UF v1.2 названо v1.1; майбутній G3 та старі посилання не всюди позначені історичними. SM посилається на UF v1.0 як журнал; DL на IP v0.1. | Мінімальне виправлення: див. 08_Plan_Review_v0.1.md.
- DEF-G4-002 | MEDIUM | OPEN | TEST-28; T-14–24 | assigned Open не підходить T-15, T-22–24; T-18 потребує Not Set, T-19 встановлений інший рівень; pending до вибору не потрібен. | Мінімальне виправлення: див. 08_Plan_Review_v0.1.md.
- DEF-G4-003 | MEDIUM | OPEN | TEST-32; T-12/13/19 | Старт S-03 несумісний T-12; T-19 не гарантує встановлений priority; origin Important може втратити ID; не задано допустимий status та інший assignee. | Мінімальне виправлення: див. 08_Plan_Review_v0.1.md.
- DEF-G4-004 | MEDIUM | OPEN | UF T-15/16/18/19/21–25; UF-08–16 | Успішні Apply не описують очищення власного pending, T-25/UF-15 не описують очищення input; UF-16 не обмежує retention перебуванням S-03. Контракти правильні. | Мінімальне виправлення: див. 08_Plan_Review_v0.1.md.
- DEF-G4-005 | MEDIUM | OPEN | TEST-10/12/13/14/15/20/21; UIR-012/013/015/016/028 | Матриця вимагає серверного відхилення стороннього assignee та інших priority, але тести не задають такі дії; Not Set лише відсутня option. TEST-13/20 описують UI, не прямий запит; TEST-21 невідомий status є, прямі заборонені пари недостатньо явно задані. | Мінімальне виправлення: див. 08_Plan_Review_v0.1.md.
- DEF-G4-006 | LOW | OPEN | UIR-006/010; TEST-05/27 | UIR-006 лише S-02-A хоча auth охоплює всі стани; TEST-05 не задає перевірку унікальності ID між двома створеннями; TEST-27 не деталізує доступ автентифікованого стороннього користувача. | Мінімальне виправлення: див. 08_Plan_Review_v0.1.md.
- DEF-G4-007 | MEDIUM | OPEN | SC S-02-C(All), S-02-B; C-01; UF T-03/04/05/06, UF-04 | SC не перелічує T-03 для C(All) (неможливий за незмінних даних, але C-02 загальний); T-03/04 дозволяють B навіть коли B уже active; UF-04 допускає B за відсутності збігів; C-01 не визначає повторний click All у A. | Мінімальне виправлення: див. 08_Plan_Review_v0.1.md.
- DEF-G4-008 | LOW | OPEN | TEST-15/16–19/26 | TEST-15/16–19 називають origin вкладку, але маршрути стартують T-01; TEST-26 T-18/19 без окремого priority precondition; TEST-16/17/19 All-гілка не відкриває Important, хоча заявляє його склад. | Мінімальне виправлення: див. 08_Plan_Review_v0.1.md.
- DEF-G4-009 | LOW | OPEN | UIR-047; TEST-24/32 | UIR-047 не посилається на TEST-04/23 для both invalid/comment validation; TEST-24 не вимагає явно очищення input після retry success; TEST-32 не називає окремо всі три pending. | Мінімальне виправлення: див. 08_Plan_Review_v0.1.md.

Актуальний висновок: PLAN NOT READY; G4 review DRAFT, очікує рішення студента. Попередні висновки G2/G3 історичні. D-01–17 APPROVED; Q-07 PARTIALLY RESOLVED; R-01 OPEN. Контроль B не проходився. Єдиний актуальний журнал — цей файл; попередні посилання на UF v1.2 означають версію, що була предметом аудиту.

## G4 — повторна перевірка (актуальний запис v1.4)
- AI-011: студент погодив усунення DEF-G4-001–009; внесено локальні виправлення, без зміни SOURCE або D.
- VER-025: програмна звірка SOURCE секцій 1–5, D-рядків до актуалізації посилання, унікальності 47 UIR/17 C/32 TEST/30 T/18 UF, явних повних посилань, 29 AC у S1 та 4 ненумерованих рядків.
- VER-026: змістова звірка виправлень, матриць і маршрутів; докази в 08_Plan_Review_v1.0.md. Не виконано майбутніх тестів.
- CHANGE-011: створено актуальний комплект восьми документів; попередні версії збережено.
- DEF-G4-001 FIXED (текстовий план): Актуальний комплект, історичні блоки, D-16 labels
- DEF-G4-002 FIXED (текстовий план): 8 незалежних Apply і втрата права
- DEF-G4-003 FIXED (текстовий план): All/Important, TL+ Open High, Critical Apply, три pending, draft/error
- DEF-G4-004 FIXED (текстовий план): Очищення власного pending/input, retention до Back, discard
- DEF-G4-005 FIXED (текстовий план): Сторонній/множинний assignee, invalid/Not Set priority, прямі запити
- DEF-G4-006 FIXED (текстовий план): Усі list states, два ID, повторне читання, сторонній доступ
- DEF-G4-007 FIXED (текстовий план): Шість допустимих маршрутів, active click без переходу
- DEF-G4-008 FIXED (текстовий план): T-01 окремо від origin; фактичний перехід Important; окремі fixtures Closed
- DEF-G4-009 FIXED (текстовий план): TEST-04/23, очищення retry, три pending
Актуальний комплект G4 (контроль B не проходився): 01_Input_Pack_v1.3.md, 02_Decision_Log_v1.3.md, 03_Screen_Map_v1.1.md, 04_User_Flows_v1.4.md, 05_Screen_Contracts_v1.1.md, 06_Traceability_Matrix_v1.1.md, 07_Test_Scenarios_v1.1.md, 08_Plan_Review_v1.0.md. Єдиний журнал: 04_User_Flows_v1.4.md.
PLAN READY — рекомендація, контроль B не проходився. Q-07 PARTIALLY RESOLVED; R-01 OPEN; 32 TEST NOT RUN. Попередні висновки NOT READY історичні.

## Контроль B — актуальний статус, 16.12.2026
Автор погодження: студент — виконавець практичної роботи, явне повідомлення у чаті. Студент погодив результати усунення DEF-G4-001–009 та PLAN READY і підтвердив проходження контролю B відповідно до методики.

Затверджений baseline (точні версії): 01_Input_Pack_v1.3.md, 02_Decision_Log_v1.3.md, 03_Screen_Map_v1.1.md, 04_User_Flows_v1.4.md, 05_Screen_Contracts_v1.1.md, 06_Traceability_Matrix_v1.1.md, 07_Test_Scenarios_v1.1.md, 08_Plan_Review_v1.0.md.

G4 — COMPLETED; PLAN READY; контроль B — PASSED BY STUDENT; UX/UI Plan — APPROVED. 8 US; 33 COVERED, 0 MISSING, 0 AMBIGUOUS; 9 FIXED, 0 OPEN дефектів G4; D-01–D-17 APPROVED; Q-07 PARTIALLY RESOLVED; R-01 OPEN; усі 32 TEST NOT RUN. G5 — READY TO START, NOT STARTED.

Студент підтвердив scope, SOURCE, покриття, контракти, маршрути, права, status transitions, Important predicate, traceability, сценарії та V/P/I. Погодження текстового плану не є тестуванням макета, прототипу або реалізації. Залишаються обмеження попереднього аудиту, невизначені інші save errors, механізм authentication та технічні параметри NFR.

Поточний робочий комплект: 01_Input_Pack_v1.3.md, 02_Decision_Log_v1.3.md, 03_Screen_Map_v1.1.md, 04_User_Flows_v1.5.md, 05_Screen_Contracts_v1.1.md, 06_Traceability_Matrix_v1.1.md, 07_Test_Scenarios_v1.1.md, 08_Plan_Review_v1.1.md. Єдиний накопичувальний журнал: 04_User_Flows_v1.5.md. Версії 04 v1.5 та 08 v1.1 є лише адміністративними доповненнями затвердженого baseline; решта шість файлів незмінні. Попередні статуси та посилання в baseline є історичними на момент його створення; цей запис має пріоритет для поточного статусу.

- AI-012 | 16.12.2026 | GPT-6.2 | Зафіксовано явне погодження студентом контролю B; G5 не розпочато.
- VER-027 | Звірено наявність восьми затверджених файлів, наступні ID журналу та незмінність попереднього тексту 04/08 за винятком заголовка; це адміністративна перевірка, не повторний аудит або виконання TEST.
- CHANGE-012 | 04 v1.5 та 08 v1.1: лише статус, baseline, посилання і журнал; попередні версії збережено.


## G5 — DRAFT, 16.12.2026
G4 COMPLETED; Control B PASSED BY STUDENT; UX/UI Plan APPROVED. G5 DRAFT — awaiting student Control C. 09_Figma_Brief_v0.1.md створено; F1/P1 не розпочато. D-01–17 APPROVED; Q-07 PARTIALLY RESOLVED; R-01 OPEN; 32 TEST NOT RUN.
- AI-013 | Створено англомовний self-contained brief за §12 та Додатком A методики, на основі затверджених контрактів; 6 базових + 8 result/state frames, REF-01 з компактними прикладами. Фіктивні дані — D-08.
- VER-028 | Повторно відкрито S1, методику, актуальні артефакти. Змістова звірка brief із 8 US/33 AC, D-01–17, матрицями, маршрутами та межами V/P/I; статичне представлення не доводить реалізацію. Програмно звірено множину 17 C-ID, точні повідомлення та predicate, 8 baseline rows і 4 Important IDs, відсутність квадратних placeholders. Не виконано TEST або Figma.
- CHANGE-013 | Створено 09_Figma_Brief_v0.1.md та 04_User_Flows_v1.6.md (лише заголовок і доданий запис); погоджені маршрути та історія незмінні.
Єдиний актуальний журнал: 04_User_Flows_v1.6.md. Решта baseline і 08_Plan_Review_v1.1.md незмінні. Контроль C не проходився.


## Контроль C — актуальний статус, 16.12.2026
Студентка — виконавиця практичної роботи — явно підтвердила самостійну перевірку brief за §12 методики та погодила його зміст, canonical frames, result/state examples, REF-01 і демонстраційні дані за умови трьох локальних уточнень. Уточнення внесено. G5 COMPLETED; Figma Brief APPROVED; Control C PASSED BY STUDENT; F1 READY TO START, NOT STARTED. Control B PASSED BY STUDENT; UX/UI Plan APPROVED; G4 COMPLETED; PLAN READY; 33 COVERED, 0 MISSING, 0 AMBIGUOUS; 9 FIXED, 0 OPEN дефектів G4. D-01–D-17 APPROVED; Q-07 PARTIALLY RESOLVED; R-01 OPEN; усі 32 TEST NOT RUN.

- AI-014 | 16.12.2026 | GPT-6.2 | Фіналізація G5 за явним погодженням студентки; F1 не розпочато.
- VER-029 | Повторно прочитано brief v0.1 та журнал v1.6. Програмно звірено diff: лише заголовок/версія, статус Purpose, уточнення службових позначень у наявному Design constraints та незалежних Apply у REF-01. Перевірено 12 секцій, 17 C-ID, відсутність квадратних placeholders, незмінність таблиці sample data і result frames. Змістово перевірено самодостатність, англомовність, межі F1 та відсутність нових функцій; решта правил збережена без змін. Це локальна перевірка, не новий повний аудит S1 або виконання TEST.
- CHANGE-014 | Створено 09_Figma_Brief_v1.0.md і 04_User_Flows_v1.7.md; попередні версії та погоджені маршрути збережено. Нових D/Q/DEF не створено.

Актуальний комплект: 01_Input_Pack_v1.3.md, 02_Decision_Log_v1.3.md, 03_Screen_Map_v1.1.md, 04_User_Flows_v1.7.md, 05_Screen_Contracts_v1.1.md, 06_Traceability_Matrix_v1.1.md, 07_Test_Scenarios_v1.1.md, 08_Plan_Review_v1.1.md, 09_Figma_Brief_v1.0.md. Baseline контролю B незмінний; 04 v1.7 — єдиний накопичувальний журнал. Наступні AI-015, VER-030, CHANGE-015, D-18, Q-12, DEF-G4-010 (лише за потреби для G4). Готовність до нового робочого чату Figma & Prototype для F1, F2, P1, G6 та контролю D; окремий запит на F1 необхідний. Figma Agent не викликано, макети й прототип не створено.


## F1 — 16.12.2026 — COMPLETED
- AI-015 | GPT-6.2 | Відновлення контексту Figma & Prototype; студентка підтвердила готовність.
- AI-016 | GPT-6.2 | Підготовлено F1 launcher за §13, лише назва вкладення адаптована; інструкція і чекліст.
- AI-017 | Figma Design Agent (модель невідома) | Один основний запит, 09 v1.0; 14 frames + REF-01, Local components; E01–E02. Тимчасова втрата мережі, без повторної генерації за підтвердженням студентки.
- AI-018 | GPT-6.2 | Аналіз E01–E14, звірка brief/contracts та §13–15, документування.
- VER-030 | Студентка: 88 PASS, 0 FAIL, 0 NOT VERIFIED; E13; статичний огляд.
- VER-031 | ChatGPT: скриншоти E03–E11 підтверджують видимі приклади; E07 поточної версії canonical ISS-003; S-01 без окремого читабельного скриншота, відсутність wiring не перевірено напряму. 0 підтверджених DEF-F1.
- VER-032 | E12 фактично надано, ZIP CRC OK, canvas.fig signature, metadata; E14 URL надано, live access та імпорт не перевірено.
- CHANGE-015 | 04 v1.8, 10_F1_Manual_Review_v1.0.md, 11_F1_Evidence_Register_v1.0.md, manifest; лише документування, без змін дизайну/brief/маршрутів. Попередні версії збережено.
F1 COMPLETED; F2 NOT STARTED — окрема інтегрована перевірка/звіт за §15, рекомендовано NO CORRECTIONS REQUIRED якщо підтвердиться відсутність невідповідностей. P1 NOT STARTED. D-01–17 APPROVED; Q-07 PARTIALLY RESOLVED; R-01 OPEN; 32 TEST NOT RUN. Контроль D не проходився. Наступні AI-019, VER-033, CHANGE-016, D-18, Q-12, DEF-F1-001 лише за фактом.


## F2 — 16.12.2026 — EXECUTED / REVIEW APPROVED / EVIDENCE PENDING
Студентка погодила F1 COMPLETED, 88 PASS, E01–E14 та обмеження; обрала маршрут A.
- AI-019 | GPT-6.2 | Підготовка F2 launcher за §15, brief v1.0, checklist і evidence E15–E24.
- AI-020 | Figma Design Agent (модель невідома) | Один інтегрований запит; CORRECTIONS MADE; E15–E18.
- AI-021 | GPT-6.2 | Аналіз E15–E22 та документування після погодження студенткою.
- VER-033 | E21: два видимі додані рядки REF-01; E19/E20: 14 frames + REF-01 + Local components. Не незалежний аудит усіх layers.
- VER-034 | Студентка підтвердила regression 88 PASS, integrated 60 PASS / 0 FAIL / 0 NOT VERIFIED / 1 N/A (H03); 0 виявлених залишкових дефектів/регресій; погодила класифікацію та обмеження.
- VER-035 | E15–E22 надано; E23 файл відсутній, збереження AFTER_REVIEW.fig та Wireframes_v2 підтверджено; E24 placeholder, URL не надано. BEFORE_REVIEW.fig незмінний за студенткою.
- CHANGE-016 | Agent CHANGE-01 | REF-01 ISS-001 Open → In Progress list row, E21; Critical, Member A; залишається Important; T-21, BR-09, AC-05.1–3 (Agent).
- CHANGE-017 | Agent CHANGE-02 | REF-01 ISS-007 Resolved → In Progress list row, E21; Critical, Lead C; залишається Important; T-24, BR-09, AC-05.1–3 (Agent).
- CHANGE-018 | Документування: 04 v1.9, 12/13 v1.0, F2 manifest; редакційне уточнення вступу; попередні записи збережено.
Обидві правки — погоджені локальні уточнення статичного представлення, не суттєві функціональні дефекти F1. NOT REPRESENTED: Agent не виявив інших відсутніх прикладів. UNRESOLVED: Q-07 PARTIALLY RESOLVED, R-01 OPEN, stale pending appearance INTENTIONALLY UNSPECIFIED; втрата права status після reassignment чинна. D-01–17 APPROVED, scope/brief/contracts/matrix/tests unchanged. V only; P/I NOT RUN; 32 TEST NOT RUN. F2 результати погоджено, остаточне завершення умовне до E23–E24. P1 NOT STARTED, G6/Control D NOT STARTED. Наступні AI-022, VER-036, CHANGE-019, D-18, Q-12 (за потреби).

## F2 closure and P1 plan approval — 16.12.2026
- AI-022 | GPT-6.2 | План P1, уточнення за погодженням студентки, інструкція P1.1.
- VER-036 | E23 AFTER_REVIEW.fig отримано, 209548 bytes, ZIP CRC OK, metadata Wireframes_v1, export 2026-12-16T17:16:11.560Z. E24 URL отримано; студентка підтвердила, що назва v1 залишилась у тому самому актуальному файлі після двох правок F2. Live canvas та внутрішні layers не перевірено. E15–E24 10/10 PROVIDED. F2 COMPLETED — APPROVED.
- CHANGE-019 | Документування: 04 v1.10, 12/13 v1.1, F2 Manifest v1.1; попередні версії збережено.
P1 plan APPROVED: окрема Prototype page, незалежні starting points, 12 підетапів, E25–E43, 63 логічні PI records (57 + PI-058–063: Back/reopen після assignment, reassignment, comment success). PF-01 Member A: ISS-003 assignee, status enabled, assignment/priority disabled; canonical Lead C незмінний. Create: шість origin contexts, після success актуальний origin, Cancel після Swap повертає незмінений calling list. Independent Apply змінює лише власне current та очищає власний pending; інші pending не застосовуються; reassignment забирає status right, stale appearance intentionally unspecified. Мінімум методики відокремлено від розширених 18 UF; копії лише за потреби. P1.1 READY — інструкція надана, виконання не підтверджено; P1.2–12 NOT STARTED. P/I NOT RUN; 32 TEST NOT RUN; Q-07 PARTIALLY RESOLVED; R-01 OPEN; D-01–17 unchanged. Наступні AI-023, VER-037, CHANGE-020, D-18, Q-12, PI-064, E25.


## P1.1 student review and P1.2 preparation — 16.12.2026
- AI-023 | GPT-6.2 | Аналіз підтвердження P1.1, перевірка доступності E25, підготовка ручної інструкції P1.2 для PI-001/003/004/011.
- VER-037 | Студентка підтвердила 24 PASS, 0 FAIL, 0 NOT VERIFIED: A3/B3/C4/D6/E3/F4/G1. Wireframes_v2 перейменовано; Wireframes і masters незмінні; Prototype містить копії S-02-A/B, native layers, instances, Auto Layout збережено; interactions/connectors/starting points не створено — усе за повідомленням студентки. BEFORE_REVIEW.fig та AFTER_REVIEW.fig наявні в каталозі. E25-A–D REPORTED, фактичні скриншоти не знайдено; незалежний огляд PENDING. P1.1 COMPLETED BY STUDENT, формальне закриття PENDING EVIDENCE.
- CHANGE-020 | Документування у 04 v1.11; попередню версію збережено. Зміни робочого середовища (назва файла, окрема сторінка, дві копії) повідомлені студенткою; затверджений дизайн не змінено за її підтвердженням.
P1.2 APPROVED BY STUDENT; інструкція надана, виконання NOT RUN. PF-01 Member A, старт S-02-A (PI-001/T-01); C-02 Important → S-02-B (PI-003/T-03), C-01 All → S-02-A (PI-004/T-05), активні вкладки без переходу (PI-011, без T-ID). On click / Navigate to / Instant для двох переходів; starting point не є кліком; жодних інших interactions. E26/E27 PENDING. UF-01/03 лише часткові маршрути, TEST-06/25/27 не пройдено. P/I NOT RUN; 32 TEST NOT RUN. F2 COMPLETED — APPROVED; D-01–17 unchanged; Q-07 PARTIALLY RESOLVED; R-01 OPEN; stale pending appearance INTENTIONALLY UNSPECIFIED. P1.3–12 NOT STARTED. Наступні AI-024, VER-038, CHANGE-021, D-18, Q-12, PI-064.


## P1 — AI-assisted generation and P1.2 student review — 16.12.2026
- AI-024 | Figma Design Prototype with Agent (model unknown) | Студентка передала запит на native prototype із затвердженим brief, лише Prototype page; фактична відповідь отримана текстом у чаті. Brief недоступний Agent; використано запит і Wireframes. REPORTED: 2 reused + 299 additional frames (80 list, 177 detail/selector, 42 overlay), 10 starting points; Wireframes/masters unchanged. Не ручне створення студенткою. Agent не виконував end-to-end tests.
- AI-025 | GPT-6.2 | Аналіз промпту/відповіді, адаптація ручного аудиту без повторної генерації, документування. Зберігаємо початковий порядок P1.1 preparation, P1.2 tabs, P1.3 details/back, P1.4 empty contexts, P1.5 overlay/cancel, P1.6 create validation/success, P1.7 assignment, P1.8 priority, P1.9 status, P1.10 comments, P1.11 permissions/independent Apply/discard, P1.12 final review. Попереднє перегрупування підетапів у відповіді чату не застосовується.
- VER-038 | Student manual review P1.2: 31 PASS, 0 FAIL, 1 NOT VERIFIED (H-04), 0 NOT RUN; A4/B4/C4/D8/E3/F3/G2/H3 PASS. PI-001/003/004/011 PASS — REPORTED BY STUDENT, baseline only; T-01/03/05 відповідні варіанти. Не повний UF або TEST. H-04 ручне налаштування не підтверджено. E25-A–D, E26/E27 та AFTER_PROTOTYPE_AGENT.fig reported, не надані в доступному каталозі; E25-AG-01/02 текст запиту/відповіді отримано, не скриншоти. Незалежний огляд canvas не виконано.
- VER-039 | Agent report analysis: 14:892 start; PI-003 14:899 / 19:2473 → 14:901; PI-012 14:896 / 19:5539 → 19:4405; PI-026 19:13530 / 19:17628 → 19:13929; PI-046 19:18511 / 19:20132 → 19:18533. Заявлені transitions не є тестами. Whitespace-only NOT REPRESENTED; self-assignment, full permissions, six create origins, PI-058–063, all independent pending outcomes NOT VERIFIED. Em dash fields, unwired result actions and 299 frames require audit; no confirmed DEF. Independent fixtures acceptable within planned simulation, not real persistence. Full 63-record physical mapping pending.
- CHANGE-021 | Agent generation reported by student; manual audit replaces recreation; no reviewer walkthrough, mass deletion or regeneration. No confirmed manual correction yet. Документування 04 v1.12; попередні версії збережено. Brief/contracts/scope unchanged.
P1 IN PROGRESS; P1.1 COMPLETED BY STUDENT / E25 PENDING; P1.2 MANUAL NAVIGATION REVIEW PASSED — FORMAL COMPLETION PENDING (H-04 and evidence). P verification PARTIAL — four PI baseline checks reported PASS; remaining PI variants NOT RUN; all 32 TEST NOT RUN as complete scenarios; I NOT RUN. V baseline unchanged by report, no new independent V review. P1.3–12 NOT STARTED; no transition to P1.3 without explicit student approval. F2 COMPLETED — APPROVED. D-01–17 unchanged; Q-07 PARTIALLY RESOLVED; R-01 OPEN; stale pending appearance intentionally unspecified. Next AI-026, VER-040, CHANGE-022, D-18, Q-12, PI-064 only if needed.


## P1.2 student approval and consolidated Block A — 16.12.2026
- AI-026 | GPT-6.2 | Зафіксовано явне погодження студенткою P1.2 та оптимізацію блоків A–E; підготовлено аудит A за brief v1.0 та §17–18 методики.
- VER-040 | Student Manual Review: 32 PASS, 0 FAIL, 0 NOT VERIFIED, 0 NOT RUN; H-04, ручне переналаштування PI-004 та повторне проходження підтверджено студенткою. P1.2 COMPLETED — APPROVED BY STUDENT. Незалежно доступний лише попередній P2_1_Evidence.docx: PI-003 settings та видимі All/Important baseline підтверджено, PI-004 before/after settings не показано читабельно; актуалізований документ і AFTER_PROTOTYPE_AGENT.fig не надані в каталозі. E26/E27 updated REPORTED, незалежна комплектність PENDING; не вважати нові докази отриманими. P1.1 student completed / E25 pending.
- CHANGE-022 | PI-004 ручне переналаштування студенткою, параметри та поведінка незмінні за її підтвердженням; 04 v1.13 адміністративне доповнення, v1.12 збережено. Блок A=P1.3+P1.4, B=P1.5+P1.6, C=P1.7+P1.8+P1.9, D=P1.10+P1.11, E=P1.12. Один чекліст і документ доказів на блок, окремі результати підетапів, без зміни PI/T/UF/TEST/Evidence IDs. §17 вимагає ручні connections і Present; групування не суперечить, допустимість AI-assisted заміни повністю ручного маршруту потребує рішення викладача.
Block A READY / NOT RUN: flow 01 baseline All/Important, same-ID details і Back (PI-009/010, T-12/13, UF-01/03); flow 02 zero dataset (PI-002/007/008, T-02/04/06); flow 03 nonmatching dataset (PI-005/006, T-04/05); active tabs PI-011 variants, Create visibility only, PI-012/T-07 deferred B. E28/E29 planned; TEST-06/07/08/25 relevant P portions only, no full PASS; TEST-25 requires 20 combinations, baseline 8 insufficient. All 32 full TEST NOT RUN. P verification PARTIAL; I NOT RUN; P1 IN PROGRESS. D-01–17, Q-07 PARTIALLY RESOLVED, R-01 OPEN, brief/contracts/scope unchanged. No new confirmed DEF. Block B not started; explicit student approval required. Next AI-027, VER-041, CHANGE-023, PI-064 only if needed.


## Block A closure and Block B approval — 17.12.2026
- AI-027 | GPT-6.2 | Аналіз початкового чекліста та Block_A_Evidence.docx; E28-A–C і E29-A–D visual review, виявлено суперечність E28-D зі скриншотами стор. 4; підготовлено цільовий prompt виправлення Details.
- AI-028 | Figma Design Agent (model unknown) | За звітом: 150 Details inspected, 73 corrected, 77 unchanged; 27 selector-only excluded; 265 field corrections (71 Description, 66 Author, 69 Created at, 59 Comments); ISS-001 0/17, 002 2/3, 003 0/30, 004 3/3, 005 2/3, 006 0/22, 007 53/53, 008 13/13, 009 0/6. 301 top-level frames, 10 starts, 272 linked controls compared unchanged; no end-to-end test. Immutable fields corrected; mutable values, pending, permissions, comments outcomes, Wireframes/masters preserved by report. Whitespace-only draft ISS-007 Important left for manual review.
- VER-041 | Initial Student Manual Review: 30 PASS, 0 FAIL/NV/NR (P1.3 16, P1.4 11, shared 3). E28-D 12/12 routes reported PASS; independent screenshots page 4 show em dash in ISS-002/004/005 Description, Author, Created at, Comments (A-FIND-01–04). E28-A/B ISS-003 and E28-C Important visual state consistent; E29-A–D empty contexts correct visually. E29-E absent in initial document. Initial results retained, not retroactively changed.
- VER-042 | Student Post-correction Manual Review A-R01–14: 14 PASS, 0 FAIL, 0 NOT VERIFIED, 0 NOT RUN; explicit approval 17.12.2026. A-FIND-01–04 FIXED — STUDENT VERIFIED; A-FIND-05 (reported whitespace-only draft) RESOLVED — STUDENT VERIFIED; exact manual edit not specified. E28-A–D initial document provided, E28-E Agent report provided, E28-F–I prepared by student report, E28-J recheck provided, E28-K backups saved by report; E29-A–D visually verified, E29-E prepared by report. Updated evidence and backups not attached, independent verification pending. P1.3/P1.4/Block A COMPLETED — APPROVED BY STUDENT. PI-009/010 baseline 12 routes, PI-002/005/006/007/008/011 empty variants P PASS reported; additional Flow 03 Details checks reported PASS. No full TEST PASS; 32 full TEST NOT RUN. P1.1 evidence pending remains.
- CHANGE-023 | Targeted Agent corrections to 73 Details frames as reported; no regeneration, no changes to approved scope or Wireframes/masters. Local finding IDs retained; no new global DEF-ID assigned. Student confirms resolution of all findings; updated evidence not independently inspected.
- AI-029 | GPT-6.2 | Block B approved to start by student; reopened brief v1.0, contracts v1.1, User Flows v1.13 and Test Scenarios v1.1. Logical PI mapping from approved conversation plan; standalone physical interaction map not available. Prepared consolidated routes and evidence plan.
- CHANGE-024 | 04_User_Flows_v1.14.md administrative update only; v1.13 and prior versions preserved. Block B P1.5/P1.6 READY — NOT RUN; six independent origins (baseline All/Important, zero All/Important, nonmatching All/Important); PI-012–021, T-07–11 plus T-13/T-12 and updated tabs; UF-05–07, UF-02 create portion; TEST-01–05/09 P portions only. E30/E31 planned. Whitespace-only input and arbitrary typing not represented; fixed ISS-009 simulation not real unique ID generation or persistence. No full TEST PASS. Block C–E NOT STARTED. P PARTIAL; I NOT RUN; P1 IN PROGRESS. D-01–17 APPROVED unchanged; Q-07 PARTIALLY RESOLVED; R-01 OPEN; brief/contracts/scope unchanged. Next AI-030, VER-043, CHANGE-025, PI-064 if needed. No transition to Block C without explicit approval.


## Block B closure — 17.12.2026
- AI-030 | GPT-6.2 | Аналіз Student Manual Review та накопичувального Block_A_Evidence(1).docx (8 сторінок), розмежування V/P/I, підготовка Final Recheck B-R01–04. Студентка підтвердила усунення всіх зауважень і самостійну повторну перевірку та запросила v1.15; це прийнято як погодження завершення блоку B, не як дозвіл почати C.
- VER-043 | Initial Block B Student Manual Review: 31 PASS, 0 FAIL, 1 NOT VERIFIED, 0 NOT RUN. P1.5-B01–03/B05–12 PASS (11); P1.5-B04 NOT VERIFIED; P1.6-B01–16 PASS (16); BLOCK-B-01–04 PASS (4). Початковий результат збережено. Шість origin contexts, overlay/Cancel, три empty validation variants, recovery, ISS-009, Back, updated tabs і reopen — P PASS REPORTED для фактично пройдених prepared routes; PI-012–021, T-07–11/12/13, UF-02 create portion, UF-05/07; UF-06 PARTIAL через whitespace-only variants NOT REPRESENTED. Не підтверджує довільне введення або серверну логіку.
- VER-044 | Independent V review of Block_A_Evidence(1).docx: p.6 default overlay and both-invalid; p.7 single-field errors and both-filled; p.8 ISS-009 Details and baseline All 9 rows. E30-A, E31-A–F visually verified; Title/Description visual structure consistent, P1.5-B04 V PASS (not real multiline input). E30-B/C/D and E31-G/H/I/J reported by student, not separately evidenced in supplied document; E31-K documentation requested. Earlier E28/E29 visible examples retained; E28-E–K/E29-E updated completeness not independently verified. No confirmed new defect.
- VER-045 | Final student confirmation: all Block B review remarks resolved and recheck performed independently. B-R01–03 explicitly PASS in checklist UI; B-R04 has no explicit individual result in UI, but general confirmation covers resolution of remarks. Do not invent a separate 4/4 numeric report. P1.5-B04 resolved at V level; original 31/1 record retained. Final evidence additions reported by student, updated document not attached; independent completeness remains pending before Control D. No functional blocker reported. P1.5/P1.6/Block B COMPLETED — APPROVED BY STUDENT; approval inferred from explicit closure confirmation and request for journal. No actual prototype changes specified; no new DEF-ID.
- CHANGE-025 | Administrative update 04_User_Flows_v1.15.md only; v1.14 and all previous artifacts preserved. Evidence consolidated in existing document by student choice; E30/E31 IDs unchanged. No new D/Q/PI/T/UF/TEST IDs; no regeneration or edits to Figma by ChatGPT. Wireframes/masters unchanged by student report.
Current status: Block A/B COMPLETED — APPROVED BY STUDENT; P1.5/P1.6 completed; Block C (P1.7–09), D and E NOT STARTED. P1 IN PROGRESS; P verification PARTIAL; I NOT RUN; all 32 full TEST NOT RUN (TEST-01–05/09 and TEST-07 relevant P portions only; whitespace-only, arbitrary input, unique ID generation, persistence and server validation not tested). P1.1 evidence pending and full physical interaction mapping pending. G6/Control D NOT STARTED. D-01–17 APPROVED unchanged; Q-07 PARTIALLY RESOLVED; R-01 OPEN; stale pending appearance intentionally unspecified; approved brief/contracts/scope unchanged. AI-assisted method acceptance remains subject to instructor; no claim of entirely manual construction. Next AI-031, VER-046, CHANGE-026, PI-064 if needed. No transition to Block C without separate student approval.


## Block C closure and Block D approval — 18.12.2026
- AI-031 | GPT-6.2 | Підготовка консолідованих маршрутів C1–C7, 40 критеріїв, E32–E34 та variant coverage; аналіз фактичного заповненого checklist і явного погодження студенткою.
- VER-046 | Student Manual Review: 40 PASS, 0 FAIL, 0 NOT VERIFIED, 0 NOT RUN. P1.7-C01–12: 12 PASS; P1.8-C01–10: 10 PASS; P1.9-C01–14: 14 PASS; BLOCK-C-01–04: 4 PASS. Усі individual results підтверджено станом інтерактивного checklist; студентка явно погодила завершення. Representative T-14–24, UF-08–14, Back/reopen, базові permissions — P PASS REPORTED у межах критеріїв. Self-assignment, reassignment handoff, priority membership, чотири status transitions та актуальні списки підтверджено студенткою. E32–E34 prepared by student report (BLOCK-C-04); незалежний огляд оновлених доказів не виконано. Матриця 16 status variants не заповнена; не присвоювати PASS повним TEST-10–21. Конкретні локальні виправлення не описані; не вигадувати їх. Блокерів не заявлено; нових DEF-ID немає.
- CHANGE-026 | Адміністративне закриття P1.7/P1.8/P1.9 та Block C COMPLETED — APPROVED BY STUDENT. 04_User_Flows_v1.16.md; попередні версії збережено. Figma не редаговано ChatGPT.
- AI-032 | GPT-6.2 | Підготовка Block D після явного дозволу студентки; повторно відкрито User Flows v1.15, Decision Log v1.3, Screen Contracts v1.1, Test Scenarios v1.1, Figma Brief v1.0. PI mapping — погоджена логічна карта з попереднього плану, не повний фізичний аудит connections. D: T-25–30, UF-15–18, T-13/12, Independent Apply T-14–24; PI-042–057/062–063; E35–38. Усі нові перевірки NOT RUN. Незалежні outcomes ISS-007 Resolved/Critical/Lead C з pending Member B/High/In Progress; окремий discard fixture Open/High/Lead C, спочатку Apply Critical. Whitespace-only та непідтримувані variants документувати без повного PASS.
Current status: Blocks A/B/C COMPLETED — APPROVED BY STUDENT; P1.10/P1.11 READY — NOT RUN; Block D approved to start; Block E NOT STARTED. P1 IN PROGRESS; P PARTIAL; I NOT RUN; 32 full TEST NOT RUN. E25 та повний physical PI mapping pending; E32–34 independent evidence review pending. G6/Control D NOT STARTED. D-01–17 APPROVED unchanged; Q-07 PARTIALLY RESOLVED; R-01 OPEN; stale pending appearance intentionally unspecified; brief/contracts/scope unchanged. AI-assisted method acceptance subject to instructor. Next AI-033, VER-047, CHANGE-027, PI-064 if needed. No Block E without separate student approval.


## Block D closure and Block E approval — 18.12.2026
- AI-033 | GPT-6.2 | Аналіз фактичного інтерактивного checklist Block D та явного погодження студенткою.
- VER-047 | Student Manual Review: 50 PASS, 0 FAIL, 0 NOT VERIFIED, 0 NOT RUN. P1.10-D01–16: 16 PASS; P1.11-P01–10: 10 PASS; P1.11-I01–10: 10 PASS; P1.11-B01–10: 10 PASS; BLOCK-D-01–04: 4 PASS. Representative UF-15–18, T-25–30, Independent Apply, Back/discard P PASS REPORTED. E35–38 prepared by student report; independent review pending. Separate permissions matrix, independent outcomes protocol, discard protocol and parameterized variant coverage not submitted; no full TEST PASS. Notes empty; exact local corrections not specified; no new confirmed DEF or reported blocker. P1.10/P1.11/Block D COMPLETED — APPROVED BY STUDENT.
- CHANGE-027 | Administrative update 04_User_Flows_v1.17.md; prior versions preserved; no Figma edits by ChatGPT. D-01–17, Q-07, R-01, approved scope and brief unchanged.
- AI-034 | GPT-6.2 | Block E explicitly approved to start. Reopened methodology §17–19, journal v1.16, brief, contracts, tests and Decision Log. Final review plan: reconcile UF-01–18, T-01–30 and logical PI-001–063 with actual connections and evidence; representative Present regression routes, starting points, overlays, Wireframes/master preservation, final export and URLs. E39 actual interaction map, E40 test report, E41 AFTER_PROTOTYPE.fig (final backup; alias of planned PROTOTYPE_FINAL.fig), E42 Design URL, E43 Prototype URL. No new verification results assigned. §17 manual connection requirement remains a methodological limitation of Agent-assisted construction; PI-004 manual reconfiguration reported, targeted Agent Details corrections recorded in CHANGE-023. No regeneration. Final review is not G6.
Current status: P1.1–P1.11 completed by student; Blocks A–D approved; P1.12 READY — NOT RUN; P1 IN PROGRESS; P PARTIAL; I NOT RUN; 32 full TEST NOT RUN. E25 and physical PI mapping pending; updated E26–38 independent completeness pending in part; E39–43 not yet provided. Whitespace-only, arbitrary input, cross-flow persistence and server logic not demonstrated; parameterized coverage not fully documented. D-01–17 APPROVED; Q-07 PARTIALLY RESOLVED; R-01 OPEN; stale pending appearance intentionally unspecified. G6 and Control D NOT STARTED. Next AI-035, VER-048, CHANGE-028, PI-064 only if needed. P1 closure requires explicit student confirmation after final review; G6/Control D require separate approval.
