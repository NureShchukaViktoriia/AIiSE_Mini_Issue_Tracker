# 08 — Plan Review v1.1
16.12.2026 | UX/UI Plan APPROVED — контроль B PASSED BY STUDENT. Адміністративна версія; попередній текст нижче збережено як історичний baseline. Актуальний статус і комплект — у заключному записі контролю B.

## Історичний аудит v0.1
16.12.2026 | G4 DRAFT — PLAN NOT READY; контроль B не проходився. Студент підтвердив завершення G3, не погоджував виправлення G4.
## Джерела та метод
Повторно відкрито SD_Spec(2).docx (S1), Mini_Issue_Tracker_UX_UI_Methodological_Guide_UA(3).docx (§11), 01_Input_Pack_v1.2.md, 02_Decision_Log_v1.2.md, 03_Screen_Map_v1.0(2).md, 04_User_Flows_v1.2.md, 05_Screen_Contracts_v1.0.md, 06_Traceability_Matrix_v1.0.md, 07_Test_Scenarios_v1.0.md. S1 §5 AC, §3 BR, §8 Release MVP/NFR; §4 Candidate MVP не є Release MVP. Аналіз тексту, не виконання тестів.
Програмно: підрахунок рядків і унікальності D=17, T=30, UF=18, C=17, UIR=47, TEST=32; усі збігаються з очікуваними. Таблиці D у IP/DL ідентичні. 29 нумерованих AC матриці збігаються з S1 included; 6 AC-09.* виключено; 4 ненумеровані пункти US-03 перевірено змістово. Перевірено явні повні T/UF/C/UIR/TEST посилання у файлах 03–07: невідомих не знайдено. Скорочені діапазони, історичні посилання та семантика перевірені вручну, не повним формальним валідатором.
## 1. Coverage Matrix
COVERED = вимога достатньо представлена в тексті, навіть якщо тестовий сценарій потребує уточнення; не PASS. MISSING = немає представлення; AMBIGUOUS = суперечливе саме правило. Усі 33 правила представлені; недоліки тестової операціоналізації винесено окремо.
| Source ID/пункт | Requirement | Coverage status | Evidence (UIR, Screen, C, Test) | Verification limits | DEF-ID |
|---|---|---|---|---|---|
| AC-01.1 | Title/Description inputs | COVERED | UIR-001; M-01; C-05/06/07; TEST-01 | V: поля Title/Description; P: введення у підключеному modal; I: реальне прийняття обох полів | — |
| AC-01.2 | Title required | COVERED | UIR-002; M-01; C-05/07; TEST-02, TEST-04 | V: помилка Title; P: підключений invalid state; I: відхилення порожнього Title без запису | — |
| AC-01.3 | Description required | COVERED | UIR-003; M-01; C-06/07; TEST-03, TEST-04 | V: помилка Description; P: підключений invalid state; I: відхилення порожнього Description без запису | — |
| AC-01.4 | ID/Open/created_at/author automatic | COVERED | UIR-004; S-03; data annotation; TEST-05 | V: приклад ID/Open/author/time; P: симульований Create; I: автоматичне формування, унікальність ID, автор із сесії, час і persistence | DEF-G4-006 |
| AC-01.5 | Not Set initial | COVERED | UIR-005; S-03; C-12; data annotation; TEST-05, TEST-14 | V: Not Set; P: симульований Create; I: початковий priority відсутній у збереженій issue | — |
| AC-02.1 | Authenticated list | COVERED | UIR-006; S-02-A; C-01; list annotation; TEST-06, TEST-27 | V: список і boundary; P: старт із заданим A; I: authentication та доступ лише членів команди | DEF-G4-006 |
| AC-02.2 | ID Title Status Priority Assignee | COVERED | UIR-007; S-02-A/B; list annotation; TEST-06, TEST-25 | V: п’ять полів рядка; P: підключений список; I: актуальні дані кожної issue | — |
| AC-02.3 | Open same ID | COVERED | UIR-008; S-02-A/B → S-03; C-04; TEST-06, TEST-25 | V: рядок і деталі; P: відкриття того самого ID; I: отримання відповідної issue | — |
| AC-02.4 | All eight detail fields | COVERED | UIR-009; S-03; data annotation; TEST-06 | V: вісім полів деталей; P: підключені деталі; I: відповідність збереженим даним | — |
| AC-02.5 | No registered issues | COVERED | UIR-010; S-02-C(All); empty annotation; TEST-07, TEST-08 | V: All empty; P: підключений empty state; I: відсутність зареєстрованих issues | — |
| US-03, AC, пункт 1 | One assignee | COVERED | UIR-011; S-03; C-10/11; TEST-10, TEST-11 | V: single select; P: вибір одного кандидата; I: збереження лише одного assignee | DEF-G4-005 |
| US-03, AC, пункт 2 | Team candidates | COVERED | UIR-012; S-03; C-10; TEST-10, TEST-12 | V: три кандидати; P: підключений вибір; I: сервер відхиляє стороннього кандидата | DEF-G4-005 |
| US-03, AC, пункт 3 | Lead only | COVERED | UIR-013; S-03; C-10/11; TEST-10, TEST-13 | V: disabled для Member; P: відсутність hotspot; I: серверна заборона assign для Member | DEF-G4-005 |
| US-03, AC, пункт 4 | Current assignee visible | COVERED | UIR-014; S-03; C-10/11; data annotation; TEST-10, TEST-11, TEST-12 | V: current assignee; P: симульований Apply; I: збереження та відображення виконавця | — |
| AC-04.1 | Four settable levels | COVERED | UIR-015; S-03; C-12/13; TEST-14, TEST-15 | V: чотири options; P: симульований вибір; I: сервер відхиляє інші рівні | DEF-G4-005 |
| AC-04.2 | Lead only | COVERED | UIR-016; S-03; C-12/13; TEST-13, TEST-14, TEST-15 | V: disabled для Member; P: відсутність hotspot; I: серверна заборона priority для Member | DEF-G4-005 |
| AC-05.1 | Current status per issue | COVERED | UIR-017; S-02/S-03; status annotation; TEST-06, TEST-16, TEST-17, TEST-18, TEST-19 | V: status кожної issue; P: підключені приклади змін; I: актуальний status кожної issue | — |
| AC-05.2 | Status details | COVERED | UIR-018; S-03; status annotation; TEST-06, TEST-16 | V: status у деталях; P: підключені деталі; I: актуальний збережений status | — |
| AC-05.3 | Status list | COVERED | UIR-019; S-02; status annotation; TEST-06, TEST-16, TEST-18 | V: status у рядку; P: Back до оновленого рядка; I: актуальний status списку | — |
| AC-06.1 | Nonempty comment | COVERED | UIR-020; S-03; C-16/17; TEST-22, TEST-23 | V: помилка empty comment; P: підключена validation; I: відхилення порожнього comment | — |
| AC-06.2 | Stored and shown | COVERED | UIR-021; S-03; C-17; comment annotation; TEST-22, TEST-24 | V: новий comment; P: симульоване додавання; I: реальне збереження та повторний перегляд | DEF-G4-004, DEF-G4-009 |
| AC-06.3 | Author stored/shown | COVERED | UIR-022; S-03; comment annotation; TEST-22, TEST-24 | V: author comment; P: симульований запис; I: автор із сесії збережений і показаний | — |
| AC-06.4 | Time stored/shown | COVERED | UIR-023; S-03; comment annotation; TEST-22, TEST-24 | V: time comment; P: симульований запис; I: реальний час створення збережений і показаний | — |
| AC-06.5 | Failed save error, no record | COVERED | UIR-024; S-03; C-17; error annotation; TEST-24 | V: error і незмінний список; P: симульована невдача; I: невдала операція не створює запис | DEF-G4-004, DEF-G4-009 |
| AC-07.1 | Initial Open | COVERED | UIR-025; S-03; status annotation; TEST-05 | V: Open після Create; P: симульований Create; I: автоматичний збережений Open | — |
| AC-07.2 | Four statuses | COVERED | UIR-026; S-03/REF-01; C-14/15; matrix; TEST-16, TEST-17, TEST-18, TEST-19, TEST-21 | V: матриця чотирьох статусів; P: підключені дозволені переходи; I: серверна перевірка статусів і переходів | — |
| AC-07.3 | New status on revisit | COVERED | UIR-027; S-03; C-15/09/04; TEST-16, TEST-17, TEST-18, TEST-19 | V: новий status; P: Back і повторне відкриття ID; I: persistence нового status | DEF-G4-008 |
| AC-07.4 | Current assignee only | COVERED | UIR-028; S-03; C-14/15; TEST-11, TEST-12, TEST-20 | V: disabled non-assignee; P: підключений рольовий приклад; I: серверна перевірка поточного assignee | DEF-G4-005 |
| AC-07.5 | Invalid status rejected | COVERED | UIR-029; S-03/REF-01; C-14/15; matrix; TEST-21 | V: відсутність невідомих options; P: немає відповідного hotspot; I: відхилення невідомого status сервером | DEF-G4-005 |
| AC-08.1 | High non-Closed included | COVERED | UIR-030; S-02-B; C-02; predicate; TEST-25, TEST-17, TEST-19 | V: High non-Closed приклади; P: підключений Important; I: реальна фільтрація High включно Resolved | DEF-G4-008 |
| AC-08.2 | Critical non-Closed included | COVERED | UIR-031; S-02-B; C-02; predicate; TEST-25, TEST-17, TEST-19 | V: Critical non-Closed приклади; P: підключений Important; I: реальна фільтрація Critical включно Resolved | DEF-G4-008 |
| AC-08.3 | Low/Normal excluded | COVERED | UIR-032; S-02-B/C; C-02; predicate; TEST-25, TEST-15 | V: Low/Normal виключені у прикладі; P: симульована зміна складу; I: реальне виключення Low/Normal | — |
| AC-08.4 | Closed excluded | COVERED | UIR-033; S-02-B/C; C-02; predicate; TEST-25, TEST-18, TEST-26 | V: Closed виключені у прикладі; P: симульований Back/All; I: реальне виключення всіх Closed | — |

Підсумок: COVERED 33, MISSING 0, AMBIGUOUS 0. Покриття не означає достатність усіх тестів.
## 2. Defect Log
Severity: MEDIUM — необхідне уточнення поведінки/маршруту або суттєва прогалина тесту; LOW — редакційна/локальна прогалина. CRITICAL/HIGH — відсутні: основні продуктові правила не суперечать S1. Блокування означає рекомендацію не проходити B і не переходити до генерації до виправлення; I-only недоліки не потребують додаткових Figma frames.
| DEF-ID | Severity | Source / тип | Plan location | Problem | Minimal fix | Блокує B/Figma |
|---|---|---|---|---|---|---|
| DEF-G4-001 | LOW | Редакційний | UF header, попереднє покриття, T-02/04/06; SM footer; DL вступ | UF v1.2 названо v1.1; майбутній G3 та старі посилання не всюди позначені історичними. SM посилається на UF v1.0 як журнал; DL на IP v0.1. | Виправити заголовок, позначити історичні блоки; актуальні посилання та тексти D-16. SM можна залишити історичним snapshot з явним supersession у review. | Ні |
| DEF-G4-002 | MEDIUM | Внутрішня суперечність | TEST-28; T-14–24 | assigned Open не підходить T-15, T-22–24; T-18 потребує Not Set, T-19 встановлений інший рівень; pending до вибору не потрібен. | Окремі fixtures: a1 unassigned TL− T-14/15; a2 assigned TL± інший кандидат T-14/16; b1 Not Set T-17/18; b2 встановлений інший рівень T-17/19; c1 Open→In Progress, c2 In Progress→Resolved, c3 Resolved→Closed, c4 Resolved→In Progress, кожен E T-20/відповідний Apply; d TL+ Open, вибрати In Progress, перепризначити іншому, T-29 без зміни; прямий запит I. Перевірити інші current незмінні та власний pending очищено. | Так |
| DEF-G4-003 | MEDIUM | Внутрішня суперечність / D-17 | TEST-32; T-12/13/19 | Старт S-03 несумісний T-12; T-19 не гарантує встановлений priority; origin Important може втратити ID; не задано допустимий status та інший assignee. | Старт S-02-A або B з TL+ Open, High, інший кандидат; T-12→T-17(Critical)→T-19→T-14(інший кандидат)→T-17(High)→T-20(In Progress), comment draft або T-26, T-13→T-12. High/Critical non-Closed зберігає ID; current Critical, Open, попередній assignee, без нового comment, усі pending порожні. Окремий A без прав: S-03 з відомою origin та доступним ID, draft/error→T-13→T-12. | Так |
| DEF-G4-004 | MEDIUM | Неповна синхронізація D-16/17 | UF T-15/16/18/19/21–25; UF-08–16 | Успішні Apply не описують очищення власного pending, T-25/UF-15 не описують очищення input; UF-16 не обмежує retention перебуванням S-03. Контракти правильні. | Дописати результати за D-16, D-11/17; у T-13/UF посилатися на discard без autosave/dialog, без нових T. | Так |
| DEF-G4-005 | MEDIUM | Пропуск перевірки SOURCE | TEST-10/12/13/14/15/20/21; UIR-012/013/015/016/028 | Матриця вимагає серверного відхилення стороннього assignee та інших priority, але тести не задають такі дії; Not Set лише відсутня option. TEST-13/20 описують UI, не прямий запит; TEST-21 невідомий status є, прямі заборонені пари недостатньо явно задані. | Додати I-only підваріанти до наявних тестів: сторонній кандидат, більше одного assignee, невідомий priority і Not Set після встановлення; прямі запити Member assign/priority, non-assignee status, E заборонені пари та невідомий status. Відхилення, current і persistence незмінні; не вигадувати HTTP-коди. | Так |
| DEF-G4-006 | LOW | Неповна простежуваність | UIR-006/010; TEST-05/27 | UIR-006 лише S-02-A хоча auth охоплює всі стани; TEST-05 не задає перевірку унікальності ID між двома створеннями; TEST-27 не деталізує доступ автентифікованого стороннього користувача. | UIR-006 охопити S-01/S-02-A/B/C; TEST-05 I: створити дві issue, різні ID, повторно прочитати поля; TEST-27 I: відхилити неавтентифікований та не-членський доступ. | Так (повнота I-плану, не макет) |
| DEF-G4-007 | MEDIUM | Внутрішня суперечність маршрутів | SC S-02-C(All), S-02-B; C-01; UF T-03/04/05/06, UF-04 | SC не перелічує T-03 для C(All) (неможливий за незмінних даних, але C-02 загальний); T-03/04 дозволяють B навіть коли B уже active; UF-04 допускає B за відсутності збігів; C-01 не визначає повторний click All у A. | Уточнити переходи між різними вкладками: T-03/04 з All A/C(All), T-05/06 з Important B/C(Important); активна вкладка без зміни, не новий T; UF-04 старт All A/C(All). SC incoming/outgoing синхронізувати. | Так |
| DEF-G4-008 | LOW | Внутрішня суперечність тестів | TEST-15/16–19/26 | TEST-15/16–19 називають origin вкладку, але маршрути стартують T-01; TEST-26 T-18/19 без окремого priority precondition; TEST-16/17/19 All-гілка не відкриває Important, хоча заявляє його склад. | Початок T-01 = authenticated start з issues, origin визначається маршрутом; TEST-26 розділити assigned/unassigned та Not Set/встановлений priority, інший кандидат/рівень; для All-гілок додати T-13→T-03 після повторного відкриття або позначити Important як окрему I-перевірку. | Так |
| DEF-G4-009 | LOW | Неповна простежуваність D-16/17 | UIR-047; TEST-24/32 | UIR-047 не посилається на TEST-04/23 для both invalid/comment validation; TEST-24 не вимагає явно очищення input після retry success; TEST-32 не називає окремо всі три pending. | Додати посилання та явні expected results; TEST-32 fixture з DEF-G4-003. | Ні |

Усі дефекти OPEN, запропоновані виправлення не внесено. 5 MEDIUM, 4 LOW; 0 HIGH/CRITICAL. Необов’язкових UX-пропозицій немає.
## Змістова звірка
- D-01: один список, desktop grayscale low fidelity, modal; SM і SC узгоджені. D-02/08: S-01 boundary, T-01/02 не login; фіктивні дані, P тільки wired. D-03: Not Set лише absence. D-04/09/10: один assignee, три кандидати, self-assign, reassign, без unassign; права перераховуються. D-05: disabled. D-06: окремі Apply, pending не current. D-07: origin tab, актуальні дані. D-11/12: comment failure без запису, retry, whitespace validation. D-13: SR-04 не розширює права. D-14/15: Create success/Cancel, два empty contexts. D-16/17: SC правильні, неповна синхронізація DEF-G4-003/004/009.
- Permission Matrix: усі A view/create/comment; лише Lead assign/priority; лише E status за BR-08.1. TL− не має status; unassigned не має E. Closed не блокує інші дії.
- Status Matrix: Open→In Progress; In Progress→Resolved; Resolved→Closed/In Progress; 8 заборонених різних пар, 4 current не переходи. TEST-21 охоплює матрицю, I уточнити DEF-G4-005.
- Important: High/Critical AND status != Closed; 6/20 позитивних, 14/20 негативних. High/Critical Resolved включені; Not Set та всі Closed виключені. TEST-25 коректний.
- Create тільки Title/Description; ID/Open/author/time/Not Set автоматичні; unassigned D-04. M-01 default/Title/Description/both invalid, Cancel. TEST-01–04/09 достатні текстово; TEST-05 уточнити.
- S-03 current read-only, C-14/15 змінюють status; відсутні fallback обов’язкових полів. Comments success/validation/error/retry, author/time; TEST-22–24 мають основні сценарії, retry уточнити.
- TEST-06–08, 10–14, 20–27: основні маршрути та права представлені; I негативні та auth уточнити. TEST-12 вибір Lead C означає T-14 перед T-15/16; явно записати при редакції. TEST-29–31 I only; NFR-02 TEST-27 лише I доводить auth. Backup/HTTPS не product screens.
- UF-03 і UF-11 виправлення збережені; UF-13 коректно повертається через All. UF-01–18 існують; UF-04 та локальні результати потребують уточнення. SM 14 frames + REF-01 — оцінка, не обов’язкова кількість; немає дублювання role×status.
- Не знайдено delete, search, bulk, attachments, AI, history, login controls або нових продуктових вимог. SOURCE і D розмежовані; D-01–17 залишаються APPROVED.
## 3. Питання
Блокуючих Q-ID немає. Q-07 PARTIALLY RESOLVED: інші save errors не задані; D-11/16/17 достатні для low fidelity і заданої симуляції. R-01 OPEN: механізм auth не заданий, D-02/08 дозволяють boundary та authenticated start. Обидва відкласти до реалізації. NFR-01 методика вимірювання, NFR-04 schedule/retention не задані; не вигадувати. Нові D/Q не потрібні.
## 4. PLAN NOT READY
Рекомендація: усунути DEF-G4-001–009, особливо маршрути, локальні результати та I-підваріанти; повторно звірити змінені рядки, потім студент вирішує контроль B. Не потрібно переписувати непорушені секції, створювати нові екрани або змінювати S1.
Фактичні зміни цього кроку: створено review та UF v1.3 лише з доповненням журналу. Виправлення погоджених артефактів не виконано. Усі 32 тести NOT RUN.
Обмеження: рецензент у тому самому чаті, не незалежний зовнішній аудит; текстовий аналіз не доводить реалізацію, повну виконуваність усіх комбінацій, Figma wiring, auth, persistence, NFR. Програмна перевірка не є доказом семантичної коректності.

## Повторний аудит 16.12.2026 — після погодження студентом усіх дев’яти виправлень
Актуальний комплект G4 (контроль B не проходився): 01_Input_Pack_v1.3.md, 02_Decision_Log_v1.3.md, 03_Screen_Map_v1.1.md, 04_User_Flows_v1.4.md, 05_Screen_Contracts_v1.1.md, 06_Traceability_Matrix_v1.1.md, 07_Test_Scenarios_v1.1.md, 08_Plan_Review_v1.0.md. Єдиний журнал: 04_User_Flows_v1.4.md.
Початковий аудит вище історичний: 0 CRITICAL, 0 HIGH, 5 MEDIUM, 4 LOW; сім блокуючих, два неблокуючих.

| DEF-ID | Початкова проблема | Змінений артефакт і пункт | Фактичне виправлення | Доказ повторної перевірки | Поточний статус |
|---|---|---|---|---|---|
| DEF-G4-001 | Неактуальні версії та labels | IP/DL поточний стан; SM/UF заголовки | Актуальний комплект, історичні блоки, D-16 labels | Заголовки та manifest звірено; історичні записи збережено | FIXED |
| DEF-G4-002 | Несумісні fixtures | TEST-28 a1–d | 8 незалежних Apply і втрата права | Звірено T-15/16/18/19/21–24 та T-29 з передумовами | FIXED |
| DEF-G4-003 | Невиконуваний старт | TEST-32 | All/Important, TL+ Open High, Critical Apply, три pending, draft/error | High і Critical залишають ID у Important; T-12 зі списку | FIXED |
| DEF-G4-004 | Неповна синхронізація | UF T-13/15/16/18/19/21–27, UF-08–16; SC | Очищення власного pending/input, retention до Back, discard | Звірено D-16/17 та D-11; без нових T | FIXED |
| DEF-G4-005 | Негативні I-only | TEST-10/13/14/15/20/21 | Сторонній/множинний assignee, invalid/Not Set priority, прямі запити | Усі запитані негативні підваріанти наявні; без HTTP-кодів | FIXED |
| DEF-G4-006 | Auth/ID | UIR-006; TEST-05/27 | Усі list states, два ID, повторне читання, сторонній доступ | Звірено BR-01, AC-01.4, NFR-02 | FIXED |
| DEF-G4-007 | Tab routes | SM/SC; T-03–06; UF-04 | Шість допустимих маршрутів, active click без переходу | Звірено непорожні/порожні fixtures | FIXED |
| DEF-G4-008 | Origin/видимий результат | TEST-15–19/26 | T-01 окремо від origin; фактичний перехід Important; окремі fixtures Closed | Звірено T-03/04/05, T-13 та доступність ID | FIXED |
| DEF-G4-009 | Неповні посилання | UIR-047; TEST-24/32 | TEST-04/23, очищення retry, три pending | Посилання існують; expected results явні | FIXED |

Програмно: SOURCE секції 1–5 IP ідентичні попередній версії; D-01–17 збережені (оновлено лише посилання D-16); 47 UIR, 17 C, 32 TEST, 30 T, 18 UF унікальні; явні повні посилання у поточних 03–07 існують; 29 нумерованих AC знайдено у S1, чотири ненумеровані рядки US-03 збережено. Змістово: звірено змінені маршрути, локальні Apply, D-11/16/17, матриці прав та 4 переходи status, Important 6 позитивних/14 негативних комбінацій; V/P лише приклади/підключені симуляції, I реальні права і persistence. Coverage 33 COVERED / 0 MISSING / 0 AMBIGUOUS (історична матриця вище зберігає доказ; UIR-006 тепер усі list states, UIR-047 також TEST-04/23). Q-07 PARTIALLY RESOLVED, R-01 OPEN — не блокують D-08. Усі 32 TEST NOT RUN.

PLAN READY — рекомендація до студентського контролю B, не його проходження. 9 FIXED, 0 OPEN; відкритих CRITICAL/HIGH/MEDIUM/LOW = 0/0/0/0. Перевірка текстова, не незалежна експертиза, не формальний валідатор скорочених посилань чи всіх маршрутів; реальна система і Figma не тестувалися.

Контроль B: студент повторно звіряє S1, AC, D, права, status, predicate, маршрути, empty/error, scope та V/P/I; за можливості другий студент рецензує; окремо підтвердити готовність і затвердити Pack/Contracts (методика §11), не автоматично. G5 не розпочато.

## Контроль B — актуальний статус, 16.12.2026
Автор погодження: студент — виконавець практичної роботи, явне повідомлення у чаті. Студент погодив результати усунення DEF-G4-001–009 та PLAN READY і підтвердив проходження контролю B відповідно до методики.

Затверджений baseline (точні версії): 01_Input_Pack_v1.3.md, 02_Decision_Log_v1.3.md, 03_Screen_Map_v1.1.md, 04_User_Flows_v1.4.md, 05_Screen_Contracts_v1.1.md, 06_Traceability_Matrix_v1.1.md, 07_Test_Scenarios_v1.1.md, 08_Plan_Review_v1.0.md.

G4 — COMPLETED; PLAN READY; контроль B — PASSED BY STUDENT; UX/UI Plan — APPROVED. 8 US; 33 COVERED, 0 MISSING, 0 AMBIGUOUS; 9 FIXED, 0 OPEN дефектів G4; D-01–D-17 APPROVED; Q-07 PARTIALLY RESOLVED; R-01 OPEN; усі 32 TEST NOT RUN. G5 — READY TO START, NOT STARTED.

Студент підтвердив scope, SOURCE, покриття, контракти, маршрути, права, status transitions, Important predicate, traceability, сценарії та V/P/I. Погодження текстового плану не є тестуванням макета, прототипу або реалізації. Залишаються обмеження попереднього аудиту, невизначені інші save errors, механізм authentication та технічні параметри NFR.

Поточний робочий комплект: 01_Input_Pack_v1.3.md, 02_Decision_Log_v1.3.md, 03_Screen_Map_v1.1.md, 04_User_Flows_v1.5.md, 05_Screen_Contracts_v1.1.md, 06_Traceability_Matrix_v1.1.md, 07_Test_Scenarios_v1.1.md, 08_Plan_Review_v1.1.md. Єдиний накопичувальний журнал: 04_User_Flows_v1.5.md. Версії 04 v1.5 та 08 v1.1 є лише адміністративними доповненнями затвердженого baseline; решта шість файлів незмінні. Попередні статуси та посилання в baseline є історичними на момент його створення; цей запис має пріоритет для поточного статусу.
