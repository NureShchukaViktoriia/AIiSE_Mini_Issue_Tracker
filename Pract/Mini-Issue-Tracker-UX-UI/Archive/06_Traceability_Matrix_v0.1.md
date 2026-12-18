# Traceability Matrix v0.1
16.12.2026 | G3 | DRAFT — не погоджено; контроль B не проходився.
S1 = SD_Spec.docx §1,3,5,8; M = Methodological Guide §9–10; IP = 01_Input_Pack_v1.1; DL = 02_Decision_Log_v1.1; SM = 03_Screen_Map_v1.0; UF = 04_User_Flows_v1.1. D-01–15 APPROVED без змін. SOURCE — S1; DERIVED — логічний висновок; PROPOSED — нове UX-рішення. A = authenticated Team Member/Lead; L = Team Lead; E = current assignee; MM−/MM+/TL−/TL+ — контексти конкретної issue. V = статичний макет; P = клікабельна симуляція; I = реалізація. V/P не доводять authentication, persistence, серверні права, NFR. Єдиний журнал — UF v1.1.

UIR-ID локальні, не нові AC-ID. Один рядок на кожний SOURCE AC. V/P/I — планові рівні, I обов’язковий для реального виконання.

| Source ID/пункт (§5 S1) | UIR-ID | Screen/State | C-ID або annotation | Test ID | Verification level | Requirement |
|---|---|---|---|---|---|---|
| AC-01.1 | UIR-001 | M-01 | C-05/06/07 | TEST-01 | V/P/I | Title/Description inputs |
| AC-01.2 | UIR-002 | M-01 | C-05/07 | TEST-02, TEST-04 | V/P/I | Title required |
| AC-01.3 | UIR-003 | M-01 | C-06/07 | TEST-03, TEST-04 | V/P/I | Description required |
| AC-01.4 | UIR-004 | S-03 | data annotation | TEST-05 | V/P/I | ID/Open/created_at/author automatic |
| AC-01.5 | UIR-005 | S-03 | C-12; data annotation | TEST-05, TEST-14 | V/P/I | Not Set initial |
| AC-02.1 | UIR-006 | S-02-A | C-01; list annotation | TEST-06, TEST-27 | V/P/I | Authenticated list |
| AC-02.2 | UIR-007 | S-02-A/B | list annotation | TEST-06, TEST-25 | V/P/I | ID Title Status Priority Assignee |
| AC-02.3 | UIR-008 | S-02-A/B → S-03 | C-04 | TEST-06, TEST-25 | V/P/I | Open same ID |
| AC-02.4 | UIR-009 | S-03 | data annotation | TEST-06 | V/P/I | All eight detail fields |
| AC-02.5 | UIR-010 | S-02-C(All) | empty annotation | TEST-07, TEST-08 | V/P/I | No registered issues |
| US-03, AC, пункт 1 | UIR-011 | S-03 | C-10/11 | TEST-10, TEST-11 | V/P/I | One assignee |
| US-03, AC, пункт 2 | UIR-012 | S-03 | C-10 | TEST-10, TEST-12 | V/P/I | Team candidates |
| US-03, AC, пункт 3 | UIR-013 | S-03 | C-10/11 | TEST-10, TEST-13 | V/P/I | Lead only |
| US-03, AC, пункт 4 | UIR-014 | S-03 | C-10/11; data annotation | TEST-10, TEST-11, TEST-12 | V/P/I | Current assignee visible |
| AC-04.1 | UIR-015 | S-03 | C-12/13 | TEST-14, TEST-15 | V/P/I | Four settable levels |
| AC-04.2 | UIR-016 | S-03 | C-12/13 | TEST-13, TEST-14, TEST-15 | V/P/I | Lead only |
| AC-05.1 | UIR-017 | S-02/S-03 | status annotation | TEST-06, TEST-16, TEST-17, TEST-18, TEST-19 | V/P/I | Current status per issue |
| AC-05.2 | UIR-018 | S-03 | status annotation | TEST-06, TEST-16 | V/P/I | Status details |
| AC-05.3 | UIR-019 | S-02 | status annotation | TEST-06, TEST-16, TEST-18 | V/P/I | Status list |
| AC-06.1 | UIR-020 | S-03 | C-16/17 | TEST-22, TEST-23 | V/P/I | Nonempty comment |
| AC-06.2 | UIR-021 | S-03 | C-17; comment annotation | TEST-22, TEST-24 | V/P/I | Stored and shown |
| AC-06.3 | UIR-022 | S-03 | comment annotation | TEST-22, TEST-24 | V/P/I | Author stored/shown |
| AC-06.4 | UIR-023 | S-03 | comment annotation | TEST-22, TEST-24 | V/P/I | Time stored/shown |
| AC-06.5 | UIR-024 | S-03 | C-17; error annotation | TEST-24 | V/P/I | Failed save error, no record |
| AC-07.1 | UIR-025 | S-03 | status annotation | TEST-05 | V/P/I | Initial Open |
| AC-07.2 | UIR-026 | S-03/REF-01 | C-14/15; matrix | TEST-16, TEST-17, TEST-18, TEST-19, TEST-21 | V/P/I | Four statuses |
| AC-07.3 | UIR-027 | S-03 | C-15/09/04 | TEST-16, TEST-17, TEST-18, TEST-19 | V/P/I | New status on revisit |
| AC-07.4 | UIR-028 | S-03 | C-14/15 | TEST-11, TEST-12, TEST-20 | V/P/I | Current assignee only |
| AC-07.5 | UIR-029 | S-03/REF-01 | C-14/15; matrix | TEST-21 | V/P/I | Invalid status rejected |
| AC-08.1 | UIR-030 | S-02-B | C-02; predicate | TEST-25, TEST-17, TEST-19 | V/P/I | High non-Closed included |
| AC-08.2 | UIR-031 | S-02-B | C-02; predicate | TEST-25, TEST-17, TEST-19 | V/P/I | Critical non-Closed included |
| AC-08.3 | UIR-032 | S-02-B/C | C-02; predicate | TEST-25, TEST-15 | V/P/I | Low/Normal excluded |
| AC-08.4 | UIR-033 | S-02-B/C | C-02; predicate | TEST-25, TEST-18, TEST-26 | V/P/I | Closed excluded |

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
| NFR-01/03/04 | UIR-043 | REF-01 | implementation annotation | TEST-29 | I |

Coverage: 33/33 SOURCE AC, 29 numbered + 4 US-03 points; 8 US. Додаткові 10 UIR не рахуються як AC. NOT RUN.
