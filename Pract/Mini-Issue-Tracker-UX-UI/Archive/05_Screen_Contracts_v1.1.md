# Screen Contracts v1.1
16.12.2026 | G3 | FINAL G3 — погоджено студентом за умови внесених уточнень; контроль B не проходився.
S1 = SD_Spec.docx §1,3,5,8; M = Methodological Guide §9–10; IP = 01_Input_Pack_v1.3; DL = 02_Decision_Log_v1.3; SM = 03_Screen_Map_v1.1; UF = 04_User_Flows_v1.4. D-01–17 APPROVED (D-01–15 без змін). SOURCE — S1; DERIVED — логічний висновок; PROPOSED — нове UX-рішення. A = authenticated Team Member/Lead; L = Team Lead; E = current assignee; MM−/MM+/TL−/TL+ — контексти конкретної issue. V = статичний макет; P = клікабельна симуляція; I = реалізація. V/P не доводять authentication, persistence, серверні права, NFR. Єдиний журнал — UF v1.4.

## Поверхні та стани
| ID | Призначення / actors / entry | Visible data (обов’язковість та absence) | Default / empty / validation / error | Incoming / outgoing T-ID; UF | Рівні доказів |
|---|---|---|---|---|---|
| S-01 | Межа authentication; A як передумова, поза демонстрацією | Mini Issue Tracker; Authentication entry — mechanism TBD | Placeholder; без login form/error | Немає click; T-01/02 старт незалежно; UF-01/02 | V межа; P старт S-02; I BR-01/NFR-02 |
| S-02-A | All; A; є issues | ID, Title, Status, Priority, Assignee; усі рядки включно Closed | Not Set, Unassigned (D-16); без load error | T-01/05/13/10; T-03/04/07/12; UF-01/03/05/11 | V поля; P tabs/details; I актуальність |
| S-02-B | Important; A; є збіги | Ті самі поля, лише predicate | Resolved включено; absence priority виключено | T-03/13/10; T-05/07/12; UF-03/13 | V приклади; P переходи; I фільтрація |
| S-02-C(All) | A; немає жодної issue | Tabs, Create Issue; No issues yet. (D-16); без рядків | All active; не load error | T-02/06/10/13; T-04/07; UF-02/04/05/07 | V empty; P Create/tab; I відсутність даних |
| S-02-C(Important) | A; немає збігів | Tabs, Create Issue; No important issues. (D-16); без рядків | Important active; All може містити issues | T-04/10/13; T-05/06/07; UF-04/05/13 | V empty; P tab; I predicate |
| M-01 | A; Create з будь-якої вкладки | Title, Description — обов’язкові, default порожні | Default; Title invalid; Description invalid; both invalid | T-07/08/09; T-08/09/10/11; UF-05/06/07 | V поля/помилки; P overlay; I validation/create |
| S-03 | A; існуючий ID або успішний Create | ID, повний Title, Description, Status, Priority, Assignee, Author, Created at; comments text/author/date-time | Поточні значення; pending; disabled; empty comments; validation/success/save error | T-11/12/14–27; T-13–30 (28–30 без переходу); UF-08–18,01/03/05 | V controls; P підготовлені результати; I права/збереження |
| REF-01 | Рецензент; поза product frames | Матриці прав/станів, приклади, source IDs | Не продуктова поверхня | Немає | V annotation; не доказ I |

S-02 є одним screen; S-02-A/B/C — його стани. S-03 не множиться на 16 екранів. M-01 overlay. REF-01 не містить hotspots. Усі обов’язкові дані існуючої issue мають значення; лише priority/assignee можуть бути відсутні. Для інших відсутніх обов’язкових даних не вигадувати fallback або error. ID/Title/Author/Created at не редагуються. Current Status — read-only відображення; зміна через C-14/C-15. Description лише для читання у S-03. Title у списку може бути скорочений, повний у деталях (M §8).

## Controls registry
Усі наведені controls видимі у відповідному стані; A — enabled, якщо не зазначено інше. Disabled не має виконуваного переходу. Точні labels D-16 APPROVED, крім SOURCE прикладу Title is required. C-ID локальні (не S1 Product Capability C-ID).
| C-ID | Surface | Label / type | Enabled / trigger | Результат / T-ID | Source / D-ID |
|---|---|---|---|---|---|---|
| C-01 | S-02 | All / tab | A; click | T-05/06 лише з Important; All active; click активної вкладки без переходу | AC-02.1/5; D-01 |
| C-02 | S-02 | Important / tab | A; click | T-03/04 лише з All; Important active; click активної вкладки без переходу | AC-08.1–4; D-01/15 |
| C-03 | S-02 | Create Issue / button | A; click | T-07; modal, origin tab | BR-02; D-01/15 |
| C-04 | S-02-A/B | Title / row link | A; існуючий рядок; click | T-12; той самий ID | AC-02.3/4 |
| C-05 | M-01 | Title / text input | A; input | локальний текст | AC-01.1/2; D-12 |
| C-06 | M-01 | Description / textarea | A; input | локальний текст | AC-01.1/3; D-12 |
| C-07 | M-01 | Create / button | A; click навіть якщо invalid | T-08/09 або T-11 | AC-01.1–5; D-12/14 |
| C-08 | M-01 | Cancel / button | A; click | T-10; без створення | D-14 |
| C-09 | S-03 | Back / button | A; click | T-13; origin tab, актуальні рядки; discard за D-17 | D-07/14/15/17 |
| C-10 | S-03 | Assignee / single select | L; вибір одного з трьох | T-14; pending | US-03 п.1–3; D-05/06/09/10 |
| C-11 | S-03 | Apply / button (Assignee) | L; валідний відмінний pending; click | T-15/16; current оновлено | US-03 п.1–4; D-04/06 |
| C-12 | S-03 | Priority / select | L; Low/Normal/High/Critical | T-17; pending | BR-05/06; D-03/05/06/13 |
| C-13 | S-03 | Apply / button (Priority) | L; валідний відмінний pending | T-18/19; current оновлено | AC-04.1/2; D-06 |
| C-14 | S-03 | Status / select | E і є наступний status | T-20; pending | BR-08/08.1; AC-07.4/5; D-05/06 |
| C-15 | S-03 | Apply / button (Status) | E і валідний наступний pending | T-21/22/23/24 | AC-07.2–5; D-06 |
| C-16 | S-03 | Comment / textarea | A; input | локальний текст | AC-06.1; D-12 |
| C-17 | S-03 | Add Comment / button | A; click | T-25/26/27 | AC-06.1–5; D-11/12 |

## Деталізація станів
M-01: default — обидва поля порожні, помилки ще не показані. Title invalid — T-08, Title is required (S1 §5 Gherkin); Description invalid — T-09, Description is required (D-16); both invalid — T-08, обидва повідомлення. Пробіли вважаються порожнім (D-12). Не створювати issue до валідного Create. Cancel у всіх станах повертає origin без створення. Автоматичні поля після T-11: ID (унікальний у I), Open, created_at, author=current user, Not Set (BR-04), assignee відсутній (D-04). Не вводяться користувачем. Новий ID видно у S-03; Back актуалізує origin, Not Set не входить Important.

S-03: для кожного Assignee/Priority/Status показувати current окремо від pending (D-06). Вибір не змінює current, права або Important. Локальний Apply застосовує тільки відповідне поле; після успіху current = pending, pending очищено (D-16). Перед Apply повторно перевірити актуальні права і допустимість значення; не застосовувати застарілий pending. Якщо право втрачено, відповідні controls disabled. Не визначати поведінку інших save errors (Q-07). Немає reset/unassign. Assignee candidates: два Team Member та один Team Lead, включно собою; фіктивні імена Member A, Member B, Lead C. Поточний assignee може бути показаний, але не є новою зміною. Priority Not Set — лише current absence, не option. Status current — не наступний option. Для Closed або unassigned status select/Apply disabled; для non-assignee T-29, для E invalid/Closed T-30; для MM assign/priority T-28. Після T-16 права перераховано, status/priority незмінні. Closed не блокує інші дозволені дії.

Comments: порожній список — No comments yet. (D-16); введений текст — pending локально. T-27: Comment is required. (D-16), без запису. T-25: новий запис з текстом, author=current user, date/time; очищення input після успіху APPROVED D-16. T-26: Could not save comment. Please try again. (D-16); список незмінний, текст збережено лише до виходу із S-03, S-03; повторний Add Comment T-25 або T-26 за результатом. Не додавати окрему Retry кнопку. Формат часу не визначає storage/timezone; фіктивний приклад 16 Dec 2026, 10:30.

## Permission Matrix (SOURCE + DERIVED + APPROVED)
| Дія | MM− | MM+ | TL− | TL+ | Source |
|---|---|---|---|---|---|
| View | Allowed | Allowed | Allowed | Allowed | AC-02.1/3 |
| Create | Allowed | Allowed | Allowed | Allowed | BR-02 |
| Comment | Allowed | Allowed | Allowed | Allowed | US-06 |
| Assign/reassign | Disabled | Disabled | Allowed | Allowed | US-03 п.3; D-04/09 |
| Change priority | Disabled | Disabled | Allowed | Allowed | BR-06; D-13 |
| Change status | Disabled | Allowed за BR-08.1 | Disabled | Allowed за BR-08.1 | AC-07.4; BR-08.1 |

Assignee — відношення, не роль. За відсутності assignee усі non-assignee. Closed: status недоступний усім; решта матриці незмінна. Неавтентифікований доступ заборонено BR-01; S-01 не реалізує перевірку.

## Status Transition Matrix (BR-08.1)
| From / To | Open | In Progress | Resolved | Closed |
|---|---|---|---|---|
| Open | Current | T-21 | Заборонено | Заборонено |
| In Progress | Заборонено | Current | T-22 | Заборонено |
| Resolved | Заборонено | T-24 | Current | T-23 |
| Closed | Заборонено | Заборонено | Заборонено | Current |
Лише E може виконати дозволену зміну. Current не перехід; невідомі значення заборонено AC-07.5.

## Important predicate (DERIVED BR-09, BR-09 1., AC-08.1–4)
`priority ∈ {High, Critical} AND status != Closed`
| Priority / Status | Open | In Progress | Resolved | Closed |
|---|---|---|---|---|
| Not Set | Ні | Ні | Ні | Ні |
| Low | Ні | Ні | Ні | Ні |
| Normal | Ні | Ні | Ні | Ні |
| High | Так | Так | Так | Ні |
| Critical | Так | Так | Так | Ні |
High+Resolved — включено; Critical+Closed — виключено; Not Set+Open — виключено. Після Apply змінюється належність за current, не pending. Back повертає origin tab, а не старий snapshot; без змін склад не змінюється.

## APPROVED та UNRESOLVED
D-16 APPROVED — конкретні англомовні labels/повідомлення, Unassigned, No comments yet., розділення current/pending візуально, очищення pending після успішного Apply та comment input після успішного Add Comment; локальний Apply disabled без валідної відмінної selection. Підстава D-03/05/06/11/12/15; не новий AC. Погоджено студентом 16.12.2026. Q-07 PARTIALLY RESOLVED: Локальний Apply, повідомлення D-16, retry D-11 та discard on Back D-17 погоджено; інші save errors не визначені. R-01 OPEN: authentication mechanism. Не потрібні нові бізнес-рішення для описаних сценаріїв; ці невизначеності залишаються поза симуляцією. NFR-01 response <1s, NFR-02 auth, NFR-03 HTTPS, NFR-04 backup — I only. US-09 Deferred; SR-10/11 Future. Немає delete/history/search/bulk/login/AI/attachments.

D-17 APPROVED (студент, 16.12.2026): Back із S-03 відкидає всі незастосовані pending values та невідправлений comment; без автоматичного Apply/Add Comment і без confirmation dialog. Успішно застосовані зміни збережені; повторне відкриття показує актуальні current values. D-11 зберігає текст після error лише до виходу із S-03. C-09/T-13; UIR-046; TEST-32.

### Visible data — деталізація
| Surface | Поле | Обов’язковість / absence |
|---|---|---|
| S-02-A/B | ID | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-02-A/B | Title | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-02-A/B | Status | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-02-A/B | Priority | Поле показано завжди; значення необов’язкове: Not Set |
| S-02-A/B | Assignee | Поле показано завжди; значення необов’язкове: Unassigned |
| S-03 | ID | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-03 | Title | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-03 | Description | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-03 | Status | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-03 | Priority | Поле показано завжди; значення необов’язкове: Not Set |
| S-03 | Assignee | Поле показано завжди; значення необов’язкове: Unassigned |
| S-03 | Author | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-03 | Created at | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-03 | Comment text | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-03 | Comment author | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| S-03 | Comment date/time | Обов’язкове для наявного запису; відсутність невалідна, fallback не визначено |
| M-01 | Title | Обов’язкове при Create; порожнє до введення |
| M-01 | Description | Обов’язкове при Create; порожнє до введення |
| S-03 | Pending assignee/priority/status | Необов’язкові; без вибору Apply disabled |
| S-03 | Comment input | Обов’язковий непорожній текст при Add Comment; default порожній |
| S-02-C(All/Important) | Tabs, Create Issue, empty message | Обов’язкові; рядків немає |
| S-01 | Назва та annotation boundary | Обов’язкові для документації; не login data |
| REF-01 | Матриці та source annotations | Службові, не продуктові дані |

Після перепризначення TL+ → TL− навіть раніше валідний pending status не застосовується: C-14/15 disabled, T-29 без зміни; перевірка актуальних прав також на сервері. D-16/17: TEST-28/32.

За незмінних даних: T-03 A→B (є збіги); T-04 A→C(Important) (є issues без збігів) або C(All)→C(Important) (немає issues); T-05 B→A або C(Important)→A (є issues); T-06 C(Important)→C(All) (немає issues). Click активної вкладки без переходу.
Актуальний комплект G4 (контроль B не проходився): 01_Input_Pack_v1.3.md, 02_Decision_Log_v1.3.md, 03_Screen_Map_v1.1.md, 04_User_Flows_v1.4.md, 05_Screen_Contracts_v1.1.md, 06_Traceability_Matrix_v1.1.md, 07_Test_Scenarios_v1.1.md, 08_Plan_Review_v1.0.md. Єдиний журнал: 04_User_Flows_v1.4.md.
