# Traceability Matrix v1.1
16.12.2026 | G3 | FINAL G3 — погоджено студентом за умови внесених уточнень; контроль B не проходився.
S1 = SD_Spec.docx §1,3,5,8; M = Methodological Guide §9–10; IP = 01_Input_Pack_v1.3; DL = 02_Decision_Log_v1.3; SM = 03_Screen_Map_v1.1; UF = 04_User_Flows_v1.4. D-01–17 APPROVED (D-01–15 без змін). SOURCE — S1; DERIVED — логічний висновок; PROPOSED — нове UX-рішення. A = authenticated Team Member/Lead; L = Team Lead; E = current assignee; MM−/MM+/TL−/TL+ — контексти конкретної issue. V = статичний макет; P = клікабельна симуляція; I = реалізація. V/P не доводять authentication, persistence, серверні права, NFR. Єдиний журнал — UF v1.4.

UIR-ID локальні, не нові AC-ID. Один рядок на кожний SOURCE AC. V/P/I — планові рівні, I обов’язковий для реального виконання.
P застосовується лише до фактично підключених у майбутньому маршрутів; статичні приклади не є клікабельними тестами. Усі варіанти заплановані, NOT RUN.

| Source ID/пункт (§5 S1) | UIR-ID | Screen/State | C-ID або annotation | Test ID | Verification level | Requirement |
|---|---|---|---|---|---|---|
| AC-01.1 | UIR-001 | M-01 | C-05/06/07 | TEST-01 | V: поля Title/Description; P: введення у підключеному modal; I: реальне прийняття обох полів | Title/Description inputs |
| AC-01.2 | UIR-002 | M-01 | C-05/07 | TEST-02, TEST-04 | V: помилка Title; P: підключений invalid state; I: відхилення порожнього Title без запису | Title required |
| AC-01.3 | UIR-003 | M-01 | C-06/07 | TEST-03, TEST-04 | V: помилка Description; P: підключений invalid state; I: відхилення порожнього Description без запису | Description required |
| AC-01.4 | UIR-004 | S-03 | data annotation | TEST-05 | V: приклад ID/Open/author/time; P: симульований Create; I: автоматичне формування, унікальність ID, автор із сесії, час і persistence | ID/Open/created_at/author automatic |
| AC-01.5 | UIR-005 | S-03 | C-12; data annotation | TEST-05, TEST-14 | V: Not Set; P: симульований Create; I: початковий priority відсутній у збереженій issue | Not Set initial |
| AC-02.1 | UIR-006 | S-01; S-02-A/B/C(All)/C(Important) | C-01/02; boundary/list annotation | TEST-06, TEST-27 | V: список і boundary; P: старт із заданим A; I: authentication та доступ лише членів команди | Authenticated list |
| AC-02.2 | UIR-007 | S-02-A/B | list annotation | TEST-06, TEST-25 | V: п’ять полів рядка; P: підключений список; I: актуальні дані кожної issue | ID Title Status Priority Assignee |
| AC-02.3 | UIR-008 | S-02-A/B → S-03 | C-04 | TEST-06, TEST-25 | V: рядок і деталі; P: відкриття того самого ID; I: отримання відповідної issue | Open same ID |
| AC-02.4 | UIR-009 | S-03 | data annotation | TEST-06 | V: вісім полів деталей; P: підключені деталі; I: відповідність збереженим даним | All eight detail fields |
| AC-02.5 | UIR-010 | S-02-C(All) | empty annotation | TEST-07, TEST-08 | V: All empty; P: підключений empty state; I: відсутність зареєстрованих issues | No registered issues |
| US-03, AC, пункт 1 | UIR-011 | S-03 | C-10/11 | TEST-10, TEST-11 | V: single select; P: вибір одного кандидата; I: збереження лише одного assignee | One assignee |
| US-03, AC, пункт 2 | UIR-012 | S-03 | C-10 | TEST-10, TEST-12 | V: три кандидати; P: підключений вибір; I: сервер відхиляє стороннього кандидата | Team candidates |
| US-03, AC, пункт 3 | UIR-013 | S-03 | C-10/11 | TEST-10, TEST-13 | V: disabled для Member; P: відсутність hotspot; I: серверна заборона assign для Member | Lead only |
| US-03, AC, пункт 4 | UIR-014 | S-03 | C-10/11; data annotation | TEST-10, TEST-11, TEST-12 | V: current assignee; P: симульований Apply; I: збереження та відображення виконавця | Current assignee visible |
| AC-04.1 | UIR-015 | S-03 | C-12/13 | TEST-14, TEST-15 | V: чотири options; P: симульований вибір; I: сервер відхиляє інші рівні | Four settable levels |
| AC-04.2 | UIR-016 | S-03 | C-12/13 | TEST-13, TEST-14, TEST-15 | V: disabled для Member; P: відсутність hotspot; I: серверна заборона priority для Member | Lead only |
| AC-05.1 | UIR-017 | S-02/S-03 | status annotation | TEST-06, TEST-16, TEST-17, TEST-18, TEST-19 | V: status кожної issue; P: підключені приклади змін; I: актуальний status кожної issue | Current status per issue |
| AC-05.2 | UIR-018 | S-03 | status annotation | TEST-06, TEST-16 | V: status у деталях; P: підключені деталі; I: актуальний збережений status | Status details |
| AC-05.3 | UIR-019 | S-02 | status annotation | TEST-06, TEST-16, TEST-18 | V: status у рядку; P: Back до оновленого рядка; I: актуальний status списку | Status list |
| AC-06.1 | UIR-020 | S-03 | C-16/17 | TEST-22, TEST-23 | V: помилка empty comment; P: підключена validation; I: відхилення порожнього comment | Nonempty comment |
| AC-06.2 | UIR-021 | S-03 | C-17; comment annotation | TEST-22, TEST-24 | V: новий comment; P: симульоване додавання; I: реальне збереження та повторний перегляд | Stored and shown |
| AC-06.3 | UIR-022 | S-03 | comment annotation | TEST-22, TEST-24 | V: author comment; P: симульований запис; I: автор із сесії збережений і показаний | Author stored/shown |
| AC-06.4 | UIR-023 | S-03 | comment annotation | TEST-22, TEST-24 | V: time comment; P: симульований запис; I: реальний час створення збережений і показаний | Time stored/shown |
| AC-06.5 | UIR-024 | S-03 | C-17; error annotation | TEST-24 | V: error і незмінний список; P: симульована невдача; I: невдала операція не створює запис | Failed save error, no record |
| AC-07.1 | UIR-025 | S-03 | status annotation | TEST-05 | V: Open після Create; P: симульований Create; I: автоматичний збережений Open | Initial Open |
| AC-07.2 | UIR-026 | S-03/REF-01 | C-14/15; matrix | TEST-16, TEST-17, TEST-18, TEST-19, TEST-21 | V: матриця чотирьох статусів; P: підключені дозволені переходи; I: серверна перевірка статусів і переходів | Four statuses |
| AC-07.3 | UIR-027 | S-03 | C-15/09/04 | TEST-16, TEST-17, TEST-18, TEST-19 | V: новий status; P: Back і повторне відкриття ID; I: persistence нового status | New status on revisit |
| AC-07.4 | UIR-028 | S-03 | C-14/15 | TEST-11, TEST-12, TEST-20 | V: disabled non-assignee; P: підключений рольовий приклад; I: серверна перевірка поточного assignee | Current assignee only |
| AC-07.5 | UIR-029 | S-03/REF-01 | C-14/15; matrix | TEST-21 | V: відсутність невідомих options; P: немає відповідного hotspot; I: відхилення невідомого status сервером | Invalid status rejected |
| AC-08.1 | UIR-030 | S-02-B | C-02; predicate | TEST-25, TEST-17, TEST-19 | V: High non-Closed приклади; P: підключений Important; I: реальна фільтрація High включно Resolved | High non-Closed included |
| AC-08.2 | UIR-031 | S-02-B | C-02; predicate | TEST-25, TEST-17, TEST-19 | V: Critical non-Closed приклади; P: підключений Important; I: реальна фільтрація Critical включно Resolved | Critical non-Closed included |
| AC-08.3 | UIR-032 | S-02-B/C | C-02; predicate | TEST-25, TEST-15 | V: Low/Normal виключені у прикладі; P: симульована зміна складу; I: реальне виключення Low/Normal | Low/Normal excluded |
| AC-08.4 | UIR-033 | S-02-B/C | C-02; predicate | TEST-25, TEST-18, TEST-26 | V: Closed виключені у прикладі; P: симульований Back/All; I: реальне виключення всіх Closed | Closed excluded |

## Додаткові правила (не додаткові AC)
| Source/D-ID | UIR-ID | Screen/State | C-ID/annotation | Test ID | Level |
|---|---|---|---|---|---|
| D-14 Cancel | UIR-034 | M-01 | C-08 | TEST-09 | V/P/I |
| D-15 Important empty | UIR-035 | S-02-C(Important) | C-02 | TEST-08 | V/P/I |
| D-04/09/10 reassign/self-assign | UIR-036 | S-03 | C-10/11 | TEST-11, TEST-12 | V/P/I |
| BR-08.1 | UIR-037 | REF-01/S-03 | C-14/15 | TEST-16, TEST-17, TEST-18, TEST-19, TEST-21 | V/P/I |
| D-06 local Apply | UIR-038 | S-03 | C-11/13/15 | TEST-28 | V/P/I |
| D-11 retry | UIR-039 | S-03 | C-17 | TEST-24 | V/P/I |
| BR-01/NFR-02; D-02 | UIR-040 | S-01 | boundary annotation | TEST-27 | V/P/I |
| D-07/03; BR-09 1. | UIR-041 | S-02/S-03 | C-09; predicate | TEST-15, TEST-18, TEST-25 | V/P/I |
| Closed no global ban (DERIVED) | UIR-042 | S-03 | C-10–17 | TEST-26 | V/P/I |
| NFR-01 | UIR-043 | REF-01 | implementation annotation | TEST-29 | I only: response time < 1 s |
| NFR-03 | UIR-044 | REF-01 | implementation annotation | TEST-30 | I only: HTTPS only |
| NFR-04 | UIR-045 | REF-01 | implementation annotation | TEST-31 | I only: backup of all data |
| D-17 APPROVED | UIR-046 | S-03 | C-09/T-13 | TEST-32 | V: Back без dialog; P: підключений discard; I: відсутність autosave, збереження застосованого |
| D-16 APPROVED | UIR-047 | M-01/S-02/S-03 | C-05/06/07/10/11/12/13/14/15/16/17; annotations | TEST-02, TEST-03, TEST-04, TEST-07, TEST-08, TEST-22, TEST-23, TEST-24, TEST-28 | V: labels/current/pending; P: підключені feedback/Apply; I: реальна локальна поведінка |

Coverage: 33/33 SOURCE AC, 29 numbered + 4 US-03 points; 8 US; 14 додаткових UIR. NOT RUN.

Актуальний комплект G4 (контроль B не проходився): 01_Input_Pack_v1.3.md, 02_Decision_Log_v1.3.md, 03_Screen_Map_v1.1.md, 04_User_Flows_v1.4.md, 05_Screen_Contracts_v1.1.md, 06_Traceability_Matrix_v1.1.md, 07_Test_Scenarios_v1.1.md, 08_Plan_Review_v1.0.md. Єдиний журнал: 04_User_Flows_v1.4.md.
