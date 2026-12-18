# F1 Manual Review v1.0 — 16.12.2026

E13: 88 PASS / 0 FAIL / 0 NOT VERIFIED — самостійний огляд студентки, не 88 незалежних перевірок ChatGPT. Формулювання та Check IDs дослівно з E13. V = видимий статичний приклад або анотація; V-partial = скриншот підтверджує приклад, повноту підтверджує студентка; S = лише підтвердження студентки/звіт Agent, без достатнього прямого скриншота. Усі рядки мають E13. Анотації не доводять виконання поведінки.

| Check ID | Student | Початкове формулювання | Додатковий доказ | Незалежний огляд |
|---|---|---|---|---|
| A-01 | PASS | Одна робоча сторінка Figma Design. | E13; E04 | V |
| A-02 | PASS | Представлено всі шість базових frames. | E13; E04 | V |
| A-03 | PASS | Представлено всі вісім result/state frames. | E13; E04/E06/E08 | V |
| A-04 | PASS | REF-01 існує окремо від продуктових frames. | E13; E04/E09 | V |
| A-05 | PASS | Screen IDs збережено у назвах frames. | E13; E04 | V |
| A-06 | PASS | Немає окремих сторінок Change Priority, Change Status або Assign Issue. | E13; E04 | V |
| A-07 | PASS | S-01 є нейтральною межею автентифікації, без login form. | E13; E02/E09 (annotation only) | S |
| A-08 | PASS | Немає надлишкових повноекранних копій для role × status combinations. | E13; E04 | V |
| B-01 | PASS | Текст представлений нативними редагованими text layers. | E13; E11 | V-partial |
| B-02 | PASS | Controls не є одним растровим зображенням. | E13; E10/E11 | V-partial |
| B-03 | PASS | Заявлені компоненти справді є Figma components. | E13; E10 | V-partial |
| B-04 | PASS | Повторювані елементи використовують instances там, де це доречно. | E13; E11 | V-partial |
| B-05 | PASS | Auto Layout використано там, де це практично. | E13; E11 | V-partial |
| B-06 | PASS | Назви layers і components зрозумілі. | E13; E10/E11 | V-partial |
| C-01 | PASS | Заголовок Issues List, вкладки All і Important та кнопка Create Issue відповідають brief. | E13; E05 | V |
| C-02 | PASS | Рядки містять ID, Title, Status, Priority та Assignee. | E13; E05 | V |
| C-03 | PASS | Title представлений як передбачений елемент переходу до деталей. | E13; E05/E09 | V |
| C-04 | PASS | All містить усі 8 baseline issues, включно з Closed. | E13; E05 | V |
| C-05 | PASS | Important містить лише ISS-001, ISS-002, ISS-003, ISS-007. | E13; E05 | V |
| C-06 | PASS | Resolved із High або Critical не виключено з Important. | E13; E05 | V |
| C-07 | PASS | Closed, Low, Normal та Not Set виключено з Important. | E13; E05/E09 | V |
| C-08 | PASS | Дані однієї заявки узгоджені між різними представленнями. | E13; E05/E07/E08/E09 | V-partial |
| C-09 | PASS | All empty та Important empty мають різні коректні повідомлення. | E13; E05/E09 | V |
| C-10 | PASS | Create Issue доступна в усіх станах списку. | E13; E05/E09 | V |
| D-01 | PASS | Create Issue представлено модальним вікном. | E13; E06 | V |
| D-02 | PASS | Є лише два поля заявки: Title і Description. | E13; E06 | V |
| D-03 | PASS | Обидва поля обов’язкові та початково порожні. | E13; E06/E09 | V-partial |
| D-04 | PASS | Є дії Create та Cancel. | E13; E06 | V |
| D-05 | PASS | Представлено окремі та спільні помилки обов’язкових полів. | E13; E06/E09 | V |
| D-06 | PASS | Повідомлення Title is required і Description is required точні. | E13; E06/E09 | V |
| D-07 | PASS | Автоматичні поля не представлені як inputs. | E13; E06 | V |
| D-08 | PASS | Created frame показує ISS-009, Open, Not Set, Unassigned та погоджені author/time. | E13; E08 | V |
| D-09 | PASS | Невалідне створення і Cancel не представлені як створення нової заявки. | E13; E09 (annotation) | V |
| E-01 | PASS | Канонічний S-03 представляє ISS-003 у контексті Lead C. | E13; E07/E09 | V |
| E-02 | PASS | Є всі 8 полів: ID, Title, Description, Status, Priority, Assignee, Author, Created at. | E13; E07 | V |
| E-03 | PASS | Поточні значення видно; read-only поля не редагуються. | E13; E07 | V-partial |
| E-04 | PASS | Є Back та всі три select/Apply пари. | E13; E07 | V |
| E-05 | PASS | Поточні значення відрізняються від pending selections. | E13; E07/E09 | V |
| E-06 | PASS | Є Comment, Add Comment та список збережених коментарів. | E13; E07 | V |
| E-07 | PASS | Назви controls відповідають затвердженим C-01–C-17. | E13; E05–E09 | V-partial |
| F-01 | PASS | Представлено Member non-assignee. | E13; E09 | V |
| F-02 | PASS | Представлено Member assignee. | E13; E09 | V |
| F-03 | PASS | Представлено Lead non-assignee. | E13; E09 | V |
| F-04 | PASS | Представлено Lead assignee. | E13; E09 | V |
| F-05 | PASS | Лише Lead має доступ до assign/reassign та priority. | E13; E09 | V-partial |
| F-06 | PASS | Лише поточний assignee має право змінювати status. | E13; E09 | V-partial |
| F-07 | PASS | Для Unassigned зміна status недоступна. | E13; E09 | V |
| F-08 | PASS | Restricted controls показано disabled, а не приховано. | E13; E07/E09 | V-partial |
| F-09 | PASS | Assignee є single select із Member A, Member B, Lead C. | E13; E09 | V |
| F-10 | PASS | Представлено self-assignment для Lead C. | E13; E09 | V |
| F-11 | PASS | Closed не блокує інші дозволені дії. | E13; E09 | V |
| G-01 | PASS | Not Set є лише display value, не selectable level. | E13; E09 | V |
| G-02 | PASS | Selectable priority: Low, Normal, High, Critical. | E13; E09 | V |
| G-03 | PASS | Існують рівно чотири статуси. | E13; E09 | V |
| G-04 | PASS | Open дозволяє лише In Progress. | E13; E09 | V |
| G-05 | PASS | In Progress дозволяє лише Resolved. | E13; E09 | V |
| G-06 | PASS | Resolved дозволяє Closed та In Progress. | E13; E09 | V |
| G-07 | PASS | Closed не має доступних next status options. | E13; E09 | V |
| G-08 | PASS | Поточний status не пропонується як next option. | E13; E09 | V |
| G-09 | PASS | Apply disabled без валідного відмінного pending або необхідних прав. | E13; E09 | V-partial |
| G-10 | PASS | Кожний Apply outcome змінює лише власне current value. | E13; E08/E09 | V-partial |
| G-11 | PASS | Три Apply outcomes ISS-007 є незалежними гілками з одного fixture. | E13; E09 | V |
| G-12 | PASS | Після reassignment показано втрату попереднім assignee права зміни status. | E13; E09 | V |
| G-13 | PASS | Приклади зміни Important membership відповідають current values. | E13; E09 | V |
| H-01 | PASS | Saved comment містить text, author і date/time. | E13; E07/E09 | V |
| H-02 | PASS | Є коректний No comments yet. state. | E13; E08/E09 | V |
| H-03 | PASS | Представлено Comment is required. без нового запису. | E13; E09 | V |
| H-04 | PASS | Comment error містить точне повідомлення про save failure. | E13; E08 | V |
| H-05 | PASS | У failure state введений текст збережено, а saved list незмінний. | E13; E07/E08 | V |
| H-06 | PASS | Success очищає input та показує погоджений новий коментар. | E13; E09 | V |
| H-07 | PASS | Retry success не створює зайвого дубліката. | E13; E09 | V |
| H-08 | PASS | Back/discard examples відкидають pending та unsent comment. | E13; E09 | V |
| H-09 | PASS | Застосовані зміни збережені у підготовлених прикладах повернення. | E13; E09 | V |
| H-10 | PASS | Back повертає до вихідної вкладки за анотацією, без вигаданого confirmation dialog. | E13; E09 | V |
| I-01 | PASS | Actor labels, T-ID, fixture annotations і source references поза product frames. | E13; E04–E09 | V-partial |
| I-02 | PASS | Немає декоративних page icons та порожніх квадратів. | E13; E05–E09 | V-partial |
| I-03 | PASS | Немає row-selection checkboxes або bulk actions. | E13; E05 | V-partial |
| I-04 | PASS | Немає search, sorting, pagination та інших непогоджених функцій. | E13; E04–E09 | V-partial |
| I-05 | PASS | Немає role switcher, unassign/reset або зайвих полів. | E13; E05–E09 | V-partial |
| I-06 | PASS | Не додано attachments, AI features або вигаданих save errors. | E13; E05–E09 | V-partial |
| I-07 | PASS | Не створено prototype connections чи backend logic. | E13; E02/E13 (statement) | S |
| J-01 | PASS | Використано grayscale low-fidelity desktop style. | E13; E03/E05–E09 | V |
| J-02 | PASS | Текст та labels читабельні й не обрізані. | E13; E05–E09 | V-partial |
| J-03 | PASS | Відступи та вирівнювання послідовні. | E13; E05–E09 | V-partial |
| J-04 | PASS | Немає накладання або виходу елементів за межі. | E13; E05–E09 | V-partial |
| J-05 | PASS | Enabled та disabled controls візуально відрізняються. | E13; E07/E09 | V |
| J-06 | PASS | Немає дубльованих actions або зайвого декору. | E13; E05–E09 | V-partial |
| J-07 | PASS | Демонстраційні дані та повідомлення відповідають brief. | E13; E05–E09 | V-partial |

## Обмеження
S-01 не має окремого читабельного скриншота; E04 підтверджує назву, E09 — опис. I-07: відсутність wiring не перевірено в Prototype panel. E07 актуальний, ISS-003. Якість усіх шарів та відсутність обрізання підтверджені студенткою; скриншоти не замінюють повний огляд. Усі 32 TEST NOT RUN.
