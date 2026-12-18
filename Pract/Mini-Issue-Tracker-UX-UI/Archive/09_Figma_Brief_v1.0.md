# Mini Issue Tracker — Figma Design implementation brief v1.0

## Purpose and scope
Create static, editable low-fidelity desktop web wireframes for the internal team issue tracker, covering Release MVP US-01–US-08: create, view, assign, prioritize, track progress, comment, update status and view important issues. The UX/UI plan passed student Control B on 16 Dec 2026; this brief is APPROVED for static wireframe generation following student Control C on 16 Dec 2026. References S1 mean the source specification; D-01–D-17 are approved UX decisions. All data and outcomes are fictional, predetermined examples (D-08).

## Design constraints
Use one working Figma Design page, editable Figma-native layers, reusable local components (tabs, rows, inputs, selects, buttons, comment entries and messages), Auto Layout where appropriate, grayscale low-fidelity styling, readable hierarchy and meaningful layer/component names. Preserve canonical IDs in frame names. Keep reviewer notes, actor labels, fixture annotations, transition annotations (including T-IDs), source references and other reference-only markings outside product frames in REF-01. Use compact control/state examples rather than complete screens for every role × status combination. Navigation annotations only; no interactive wiring. (D-01/02/08)

## Canonical screens/states with exact IDs
Create six base frames:

| ID | Purpose | Content reference |
|---|---|---|
| S-01 | Authentication boundary | Mini Issue Tracker; neutral annotation “Authentication entry — mechanism TBD”; non-clickable boundary, not a login screen. Demo starts already authenticated at S-02. (BR-01; D-02) |
| S-02-A | Issues List / All | Populated list, All active |
| S-02-B | Issues List / Important | Same list component and dataset, Important active |
| S-02-C | Empty | Base example All empty; reuse for separate Important empty context |
| M-01 | Create Issue modal | Overlay on calling list, default empty inputs |
| S-03 | Issue Details | Canonical example ISS-003 viewed by Lead C |

S-02-A/B/C are states of one product screen, not separate features. REF-01 is a non-product reference section on the same page, without hotspots. (D-01/15)

## Required labels/data
- S-02: header `Issues List`, tabs `All` and `Important`, action `Create Issue`. Rows: `ID`, `Title`, `Status`, `Priority`, `Assignee`. Title is the row link; it may be shortened in the list but is complete in details. All includes every issue, including Closed. (AC-02.1–5; AC-05.1/3)
- M-01: `Title` text input and `Description` multiline input, both required, initially empty; only these two issue inputs. `Create` and `Cancel`. Successful Create produces a generated unique ID, Open, created_at, author = current authenticated user, absent priority and absent assignee. These automatic fields are not inputs. (AC-01.1–5; AC-07.1; BR-02–04; D-03/04/14)
- S-03: `ID`, `Title`, `Description`, `Status`, `Priority`, `Assignee`, `Author`, `Created at`; all current values visible, including read-only current Status. ID, Title, Description, Author and Created at are read-only. Each saved comment shows text, author and creation date/time. (AC-02.4; AC-05.2; US-03 fourth unnumbered criterion; AC-06.2–4)
- Display absent priority as `Not Set` and absent assignee as `Unassigned`. All other required data must have values; do not invent fallback states. (D-03/16)

## Controls and permissions
Exactly three predefined team members: Member A and Member B (Team Member), Lead C (Team Lead). Only authenticated team members have access. Assignee is an issue-specific relationship, not a global role. (BR-01)

| Action | Team Member non-assignee | Team Member assignee | Team Lead non-assignee | Team Lead assignee |
|---|---|---|---|---|
| View | Allowed | Allowed | Allowed | Allowed |
| Create | Allowed | Allowed | Allowed | Allowed |
| Comment | Allowed | Allowed | Allowed | Allowed |
| Assign/reassign | Disabled | Disabled | Allowed | Allowed |
| Set/change priority | Disabled | Disabled | Allowed | Allowed |
| Change status | Disabled | Allowed only for valid next status | Disabled | Allowed only for valid next status |

Show restricted controls disabled, not hidden. No assignee means nobody has status-change permission. Closed disables status changes only; other actions retain the matrix permissions. (US-03; BR-02/06/08; AC-04.2; AC-07.4; D-05/09/13)

| C-ID | Surface | Exact label / control | Intent |
|---|---|---|---|
| C-01 | S-02 | All / tab | T-05/06 |
| C-02 | S-02 | Important / tab | T-03/04 |
| C-03 | S-02 | Create Issue / button | T-07; available in every list state |
| C-04 | S-02-A/B | Title / row link | T-12 |
| C-05 | M-01 | Title / text input | Local input |
| C-06 | M-01 | Description / textarea | Local input |
| C-07 | M-01 | Create / button | T-08/09/11; available even for invalid input |
| C-08 | M-01 | Cancel / button | T-10 |
| C-09 | S-03 | Back / button | T-13 |
| C-10 | S-03 | Assignee / single select | T-14; candidates Member A, Member B, Lead C, including Lead self-assignment |
| C-11 | S-03 | Apply / adjacent Assignee button | T-15/16 |
| C-12 | S-03 | Priority / select | T-17; Low, Normal, High, Critical only |
| C-13 | S-03 | Apply / adjacent Priority button | T-18/19 |
| C-14 | S-03 | Status / select | T-20; only permitted next statuses |
| C-15 | S-03 | Apply / adjacent Status button | T-21–24 |
| C-16 | S-03 | Comment / textarea | Local input; initially empty |
| C-17 | S-03 | Add Comment / button | T-25/26/27 |

For Assignee, Priority and Status, distinguish current value visually from pending selection. Selection alone never changes current data, permissions or Important membership. Each adjacent Apply is disabled unless the actor is currently authorized and the pending value is valid and different. Successful Apply stays on S-03, changes only its own current field, clears only its own pending, and never automatically applies other pending values. Assignment is single-person; reassignment preserves status and priority, revokes the former assignee's status permission and grants the new assignee permission subject to valid next status. A previously prepared status selection cannot be applied after losing permission; do not prescribe a new appearance for that stale pending. (US-03, four unnumbered criteria; AC-04.1/2; AC-07.2–5; D-04/06/09/10/16)

## Status transitions
Exactly four statuses and four permitted transitions (BR-07/08.1):

| Current status | Permitted next status options |
|---|---|
| Open | In Progress (T-21) |
| In Progress | Resolved (T-22) |
| Resolved | Closed (T-23), In Progress (T-24) |
| Closed | None; status select and Apply disabled |

Current status is not a next option. All other transitions and unknown values are forbidden. Successful status change is shown in the list and on the next detail view of the same ID. (AC-05.1–3; AC-07.2–5)

## Important predicate
`priority ∈ {High, Critical} AND status != Closed`

Use current values only. Resolved is not Closed. Low, Normal, Not Set and every Closed issue are excluded. (BR-09; BR-09 1.; AC-08.1–4)

## Required empty/error examples
Use exact messages below. Text containing only whitespace counts as empty; no new length limits. (D-11/12/15/16)

| State | Message | Required outcome |
|---|---|---|
| S-02-C(All) | No issues yet. | Zero registered issues; All active; tabs and Create Issue remain |
| S-02-C(Important) | No important issues. | Zero matching issues; Important active; tabs and Create Issue remain |
| M-01 Title invalid | Title is required | No issue; retain modal |
| M-01 Description invalid | Description is required | No issue; retain modal |
| M-01 both invalid | Title is required; Description is required | Both messages separately; no issue |
| S-03 no comments | No comments yet. | Empty saved-comment list |
| S-03 empty comment | Comment is required. | No new comment |
| S-03 comment save error | Could not save comment. Please try again. | Stay in details; saved list unchanged; retain entered text for retry via Add Comment until leaving S-03 |
| S-03 comment success | No additional message required | Show new saved entry with text, current actor as author and date/time; clear input |

Default modal has no validation messages. Empty list is not a loading error. Comment error is a prepared outcome, not a real failure. (AC-01.2/3; AC-02.5; AC-06.1–5)

## Navigation intent
Annotate the following, without wiring interactions:
- T-01/02: authenticated demo starts at All populated or All empty; no click from S-01.
- T-03: S-02-A to S-02-B when matches exist. T-04: S-02-A or S-02-C(All) to S-02-C(Important) when no matches exist. T-05: S-02-B or S-02-C(Important) to S-02-A when issues exist. T-06: S-02-C(Important) to S-02-C(All) when no issues exist. These assume unchanged data; clicking the active tab does nothing.
- T-07: Create Issue opens M-01, retaining origin tab. T-08/09: invalid Create stays in modal. T-10: Cancel from default or invalid modal restores calling list state without creation. T-11: valid Create opens S-03 of the new issue.
- T-12: Title opens S-03 for the same ID. T-13: Back returns to the origin tab with current data, not an old snapshot; use its empty state if needed. Back discards all unapplied assignee/priority/status selections and unsent comment text (including retained error text), without autosave or confirmation dialog. Successful changes remain; reopening shows current values. (D-07/14/15/17)
- T-14–24: local selection/Apply examples stay in S-03 as specified above. T-25–27: comment outcomes stay in S-03. T-28–30: restricted or invalid actions have no executable transition and no data change.

## Sample data
All examples are fictional (D-08). Use the following shared baseline for S-02-A/B and any detail examples. Dates are display examples, not a storage/timezone specification. All creation dates are 16 Dec 2026; times below complete the Created at field.

| ID | Title | Description | Status | Priority | Assignee | Author | Time |
|---|---|---|---|---|---|---|---|
| ISS-001 | Login fails | Application crashes after login. | Open | Critical | Member A | Member B | 09:00 |
| ISS-002 | Slow report | Report takes too long to load. | In Progress | High | Member B | Member A | 09:05 |
| ISS-003 | Incorrect total | Summary total differs from item totals. | Resolved | High | Member A | Lead C | 09:10 |
| ISS-004 | Broken link | Help link opens a missing page. | Closed | Critical | Member B | Member A | 09:15 |
| ISS-005 | Label typo | Settings label contains a typo. | Open | Normal | Unassigned | Member B | 09:20 |
| ISS-006 | Missing hint | Input field lacks a helpful hint. | Open | Not Set | Unassigned | Member A | 09:25 |
| ISS-007 | Duplicate entry | Saving once produces duplicate entries. | Resolved | Critical | Lead C | Member B | 09:30 |
| ISS-008 | Layout overlap | Text overlaps at the edge of the panel. | In Progress | Low | Member A | Lead C | 09:35 |

Baseline Important rows: ISS-001, ISS-002, ISS-003, ISS-007 only. Canonical S-03 ISS-003, actor Lead C, has one saved comment: “The corrected total is ready for review.” — Member A, 16 Dec 2026, 10:30. Other baseline issues have no comments. Keep identical IDs, fields and comments in related views unless a named result changes them.

### Prepared result/state frames (eight additional frames; not new screen IDs)
Use independent branches of the baseline unless a sequence is explicitly stated. Actor/fixture annotations belong in REF-01.

| Frame name | Fixture and visible result |
|---|---|
| M-01 / Both invalid | Empty inputs; both required messages |
| S-03 / Created | Member A creates ISS-009, Title Export fails, Description Export stops before completion., Open, Not Set, Unassigned, Author Member A, Created at 16 Dec 2026, 11:00; no comments |
| S-03 / Assignment result | Lead C assigns ISS-006 to Member B; other values unchanged |
| S-03 / Priority result | Lead C sets ISS-006 to High from Not Set; other values unchanged; independent of assignment result |
| S-03 / In Progress result | Member A changes ISS-001 Open to In Progress |
| S-03 / Resolved result | Continuation of preceding ISS-001 branch: Member A changes In Progress to Resolved |
| S-03 / Closed result | Continuation of ISS-001 branch: Member A changes Resolved to Closed |
| S-03 / Comment error | Lead C on ISS-003 enters “Please verify the total again.”; save error, original comment remains |

### REF-01 compact examples and annotations
Provide these compact examples, not additional complete product screens:
- Four permission contexts using ISS-003: Member B non-assignee, Member A assignee, Lead C non-assignee; Lead C assignee using ISS-007. Show actual enabled/disabled select and Apply controls, with Apply disabled when no valid distinct pending exists.
- Four current status examples: ISS-001 Open, ISS-002 In Progress, ISS-003 Resolved, ISS-004 Closed, each viewed by its assignee; show permitted next options. Also show unassigned ISS-006 status disabled.
- Three pending selections on ISS-007 viewed by Lead C: Member B, High, In Progress. Current remains Lead C/Critical/Resolved. Show each independent Apply outcome starting from the same initial fixture (Lead C/Critical/Resolved with all three pending selections); these are separate branches, not a sequence of three Apply actions. For reassignment to Member B show status controls disabled and no application of prepared status. Include self-assignment example Lead C selects and applies Lead C on ISS-006 (independent branch). Show Resolved to In Progress result on ISS-007 as a separate branch.
- Important empty context: independent dataset containing only baseline ISS-004, ISS-005, ISS-006 and ISS-008; All is populated. Separate zero-issue dataset for All empty (and its Important empty counterpart). Neither dataset is the populated baseline.
- Individual Title-invalid example (Description “Export stops before completion.”); individual Description-invalid example (Title “Export fails”); both-invalid frame above. These are independent modal fixtures, no created record.
- Comment ready, empty validation, success and retry success: ISS-003, Lead C, draft “Please verify the total again.”; success adds this entry with Lead C, 16 Dec 2026, 11:05 and clears input. Error branch uses the named error frame; retry success uses the same prepared successful entry, not a duplicate. No-comments example ISS-006.
- Back/discard example: ISS-001 viewed by Member B for comment-only discard (non-assignee). For all-three-pending discard, use independent fixture ISS-007 with initial Open and High, Lead C assignee; apply Critical first, then prepare Member B/High/In Progress and the comment draft above. Annotate Back and reopen: Critical/Open/Lead C retained, all three pending and draft absent, no new comment. Include failed-comment variant with retained text before Back. This independent fixture is not the baseline ISS-007.
- Annotate list membership changes after priority/status Apply and Back: ISS-006 High result enters Important; ISS-001 Closed result leaves Important but remains in All; ISS-003 High to Low independent result leaves Important; Resolved result stays included. Show compact updated rows or list excerpts, not full duplicate pages.

## Exclusions
Do not add page icon placeholders, decorative squares, branding, decorative imagery, row-selection checkboxes, bulk controls, search, sorting, pagination, dashboards, analytics, notifications, user administration, role switcher, title/description editing after creation, deletion, change history, attachments, AI features, extra issue metadata, multiple assignees, unassign/reset, extra status or priority values, separate operation pages, extra Retry button, login form or invented authentication method. Not Set is display-only, never a selectable priority. No backend, database, real persistence, executable conditional logic, coded permission checks, clickable prototype connections or Agent file export. Do not invent other save errors (Q-07 partially resolved) or authentication mechanism (R-01 open). These do not block static design (D-08).

## Acceptance checklist
Before reporting completion, check the design against these criteria; report actual frames/components and any unrepresented state or uncertainty, not assumed compliance.

| Source coverage | Required visual evidence (V) | Later verification limits |
|---|---|---|
| US-01, AC-01.1–5 | Two inputs, required errors, prepared created details | P: prepared Create/Cancel; I: validation, unique ID, automatic fields, persistence |
| US-02, AC-02.1–5 | Boundary, list fields, same-ID details, All empty | P: navigation; I: authenticated team access and actual data |
| US-03, four unnumbered criteria | Single select, three candidates, Lead-only controls, current assignee | P: prepared Apply; I: actual authorization and single valid team assignee |
| US-04, AC-04.1–2 | Four selectable levels, disabled Member controls | P: prepared Apply; I: actual allowed values and authorization |
| US-05, AC-05.1–3 | Current status in every row and details | P: prepared updated views; I: actual current stored status |
| US-06, AC-06.1–5 | Validation, saved text/author/time, error with unchanged list | P: prepared outcomes; I: validation, stored text/author/time and failed-save no record |
| US-07, AC-07.1–5 | Open default, four statuses, permitted options, result and disabled non-assignee | P: prepared changes and revisit; I: actual persistence, current-assignee authorization and rejection of invalid values/transitions |
| US-08, AC-08.1–4 | Matching list, excluded examples and empty Important | P: prepared filtering outcomes; I: actual predicate evaluation |

Confirm exact IDs and labels, all four permission contexts, all four status examples, consistent fixtures, all required empty/validation/error states, local Apply and Back annotations, and editable native layers with reusable components. V means static representation only; P means later connected simulation; I means implementation verification. NFR-01 response under 1 second, NFR-02 authentication, NFR-03 HTTPS and NFR-04 backup are I-only, not design evidence. No test is executed by this brief.
