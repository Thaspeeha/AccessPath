# AccessPath

**Everyone records what patients need. AccessPath proves it was done.**

AccessPath is an Odoo 19 Community app that turns a patient's accessibility needs into appointment-linked tasks, checks them against real staff, rooms and equipment, gets a manager's approval for any workaround, and asks the patient whether each one was actually delivered.

Built by **Team PyO(n)eers** (Insia, Thaspeeha, Nizalia, Sanjitha) for the **Odoo Hackathon 2026, Dubai**, theme *Above and Beyond*.

---

## The problem

78% of hospital staff know how to book an interpreter, but only 7% of patients who need one always get one. Hospitals are good at *recording* needs and bad at *acting* on them: requests get lost between teams, nobody checks before the day, and nobody asks the patient afterwards. No module on the Odoo App Store arranges, escalates and verifies patient accommodations.

## What AccessPath does

1. **Record:** reception records the patient's needs, by voice or text. Gemini suggests matching need types; a person approves them.
2. **Book:** a normal Odoo Calendar appointment. AccessPath creates the accommodation plan automatically.
3. **Check:** every need is routed to its owning department and checked against real resources (leave, double bookings).
4. **Detect:** anything missing turns the visit **At Risk** and alerts the right people.
5. **Resolve:** staff see ranked alternatives. A workaround counts only when the patient agrees **and a manager approves**.
6. **Deliver:** staff tick each accommodation off on the day.
7. **Verify:** the patient confirms each item through a one-time link (English or Arabic), or staff record it by phone. Staff's record and the patient's answer are kept separately and disagreements are flagged.
8. **Learn:** a live dashboard, a kanban Readiness Board and gap reports show where the hospital keeps failing.

### Above and beyond
- **Beyond recording:** every need becomes a task someone arranges and checks.
- **Beyond "staff said so":** workarounds need patient agreement and a second person's approval.
- **Beyond the visit:** the patient has the final word on whether it happened.

---

## Modules

| Module | Built by | Purpose | Depends on |
|---|---|---|---|
| `access_path` | Insia | Core: departments, need types, plans and plan lines, readiness engine, roles and record rules, patient medical record, Command Centre dashboard, Readiness Board, reports | `mail`, `contacts`, `calendar` |
| `access_path_resources` | Nizalia | Rooms, staff, equipment and slots; automatic assignment with row locking; Calendar integration; patient confirmation page; Visit Brief PDF; Find Another Date | `access_path`, `calendar` |
| `access_path_resolve` | Sanjitha | External providers, ranked alternatives, Find Alternatives wizard, propose/approve flow, hourly escalation, automated tests | `access_path`, `access_path_resources`, `mail` |
| `access_path_ai` | Thaspeeha | Gemini need suggestions with staff approval, visit briefings, dashboard interpretation, voice input, AI settings | `access_path`, `base_setup` |
| `access_path_demo` *(optional)* | Whole team | Synthetic Dubai hospital: users per role, departments, resources, 10 patients, upcoming visits, 8 weeks of history | all four |

All modules: version `19.0.1.0.0`, licence LGPL-3. No Enterprise module and no HR app is required.

---

## Installation

**Requirements:** Odoo 19 Community, PostgreSQL, Python `requests` (already required by Odoo).

1. Copy the five `access_path*` folders into a folder on your addons path.
2. Restart Odoo and update the apps list (Apps → Update Apps List, in developer mode).
3. Install **AccessPath - Dubai Sample Data**. It installs the other four automatically. For a clean install without sample data, install `access_path_ai` and `access_path_resolve` instead.

Command line alternative:

```bash
python odoo-bin -c odoo.conf -d <database> -i access_path_demo --stop-after-init
# upgrade after a code change
python odoo-bin -c odoo.conf -d <database> -u access_path,access_path_resources,access_path_resolve,access_path_ai --stop-after-init
```

### Gemini API key (optional)

AccessPath works without AI; staff then tick needs by hand. To turn AI on, set a Google Gemini API key in one of these places (checked in this order):

1. **AccessPath → Configuration → Settings → AI Assistant** (stored as a system parameter)
2. `accesspath_ai_api_key = ...` in `odoo.conf`
3. The `GEMINI_API_KEY` environment variable

The key is read only on the server and never sent to the browser. If the chosen model is unavailable, AccessPath falls back to other Gemini models.

### Before a demo

As admin: **AccessPath → Configuration → Reload Sample Data**. It refreshes all dates to today and clears test bookings.

---

## Demo accounts

Created by the sample data module. Synthetic data only; change the password after the event.

| Login | Password | Role |
|---|---|---|
| `admin` | your own | Administrator |
| `manager@accesspath.example` | `accesspath` | Manager (Hessa Al Falasi) |
| `reception@accesspath.example` | `accesspath` | Receptionist (Reem Haddad) |
| `ahmed.saeed@accesspath.example` | `accesspath` | Department Employee, Interpreting Services |
| `yousef.karim@accesspath.example` | `accesspath` | Department Employee, Facilities and Estates |

### Suggested demo flow (about 2.5 minutes)

Use three browser windows (normal, private, second browser):

1. **Reem (reception):** Patients → Sarah Ahmed → Accessibility → **Analyse with Gemini** → **Approve Suggestions**. Appointments → New → Sarah, tomorrow 10:00, Neurology → Save. The status bar shows **Request At Risk**: the interpreter is on leave.
2. **Ahmed (Interpreting):** Visit Readiness → My Tasks → **Find Alternatives** → choose Omar, tick *suitable* and *Patient agreed* → **Confirm Alternative**. It is sent for approval.
3. **Hessa (manager):** Visit Readiness → **Approvals** → **Approve**. The **Command Centre** updates by itself.
4. **Reem:** the plan is **Ready** → **Mark Visit Delivered** → **Record Patient Feedback** (interpreter: *Not received*). Staff and patient now disagree, and the dashboard shows it.

---

## Roles and security

Roles are cumulative: each includes everything below it.

| Role | Can | Cannot |
|---|---|---|
| Department Employee | See and update tasks of their department or assigned to them; propose alternatives; record delivery | Read patient profiles or medical data; approve alternatives; see other departments' tasks |
| Receptionist | Create and edit patients, approve AI suggestions, book visits, see all plans, Command Centre | Approve alternatives; change configuration |
| Manager | Everything above, plus approve or reject alternatives, reports, AI dashboard interpretation | Change configuration |
| Administrator | Everything, plus departments, need types, resources, providers, AI settings, sample data | – |

Security is enforced in layers, not only by hidden buttons:

- **Groups:** four roles under one AccessPath privilege (`res.groups.privilege`). Odoo's system admin implies AccessPath Administrator. Receptionists imply *Contact Creation* so they can save patients.
- **Access rights:** `ir.model.access.csv` per model and role.
- **Record rules:** employees see only lines where they are the coordinator or a department member, and only plans containing such lines. Receptionists and up see everything.
- **Field groups:** every patient field (needs, consent, medical history, allergies, insurance, AI suggestions) is restricted to Receptionist and up.
- **Server checks:** only managers approve, nobody approves their own proposal, a visit cannot be marked delivered while anything is missing, the dashboard and AI interpretation check the role.
- **Patient link:** random token, single use, expires after 7 days; the page shows need names only, no patient name or clinical details.

### AI and privacy

- Gemini receives the patient's own words and the hospital's list of need types; never the patient's name, age or diagnosis.
- Suggestions are stored in separate holding fields and only become real needs when a person clicks **Approve**.
- AI output is filtered to names that exist in the hospital's list.
- AI never changes a status.

---

## How it uses the Odoo 19 framework

- **ORM:** `_inherit` on `res.partner` and `calendar.event`, `mail.thread` and `mail.activity.mixin` on plans, stored computed fields (`readiness`, `progress`, `item_count`), `@api.model_create_multi`, `models.Constraint`, `aggregator=`, `self.env._()`.
- **Readiness engine:** one stored compute on the plan, recomputed whenever a line changes. Order: Draft, At Risk, Pending, Incomplete, Done, Ready.
- **Concurrency:** `SELECT ... FOR UPDATE` on candidate resources, so two simultaneous bookings never take the same interpreter.
- **Wizards:** `TransientModel` for Find Alternatives, Record Patient Feedback and Find Another Date.
- **Scheduled action:** hourly `ir.cron` escalation that calls the same method as the manual button.
- **Reporting:** `_table_query` SQL models for pivot and graph; QWeb PDF Visit Brief with `web.external_layout`.
- **Public controller:** `@http.route(auth='public')` for the bilingual patient confirmation page.
- **Owl frontend:**
  - Command Centre: an `ir.actions.client` component with SVG charts and drill-downs to the records behind each number.
  - Live updates: `_bus_send` on the server and `bus_service.subscribe` in the browser, with 30-second polling as a fallback.
  - Readiness Board: a custom kanban (`js_class`) extending `KanbanController` with a patient side panel, column progress bars and sums.
  - Voice input: a widget that extends `TextField` and uses the browser's speech recognition.
- **Views:** Odoo 19 syntax throughout: `<list>`, `<chatter/>`, `invisible=` expressions, kanban `t-name="card"`, settings `<app>/<block>/<setting>`. Standard screens are changed only by inherited views with XPath.

---

## Tests

`access_path_resolve/tests/test_resolve.py` (Odoo `TransactionCase`), all passing on Odoo 19:

| Test | Proves |
|---|---|
| `test_resolve_needs_agreement` | An alternative is refused without the patient's agreement |
| `test_alternatives_and_wizard` | Options are ranked free → external → busy, and the wizard confirms a line |
| `test_employee_proposes_manager_approves` | Record rules, field groups, propose → approve, no self-approval |
| `test_readiness_outcomes_and_no_double_booking` | Readiness edge cases; one resource never assigned to two overlapping visits |

Run them with:

```bash
python odoo-bin -c odoo.conf -d <test_database> -u access_path_resolve --test-tags /access_path_resolve --stop-after-init
```

---

## Project structure

```
access_path/                 core
  models/                    plan.py, requirement_type.py, department.py, res_partner.py,
                             patient_medical.py, dashboard.py, gap_report.py, live_refresh.py
  wizard/                    feedback_wizard.py
  security/                  roles, record rules, access rights
  views/                     plans, Readiness Board, patients, menus, reports
  static/src/                Command Centre (js, xml, scss), Readiness Board kanban
access_path_resources/
  models/                    resource.py, calendar_event.py, plan.py, plan_line.py, slot_finder.py
  controllers/               public patient confirmation page
  report/                    Visit Brief PDF
access_path_resolve/
  models/                    provider.py, plan_line.py, resolve_wizard.py
  data/ir_cron.xml           hourly escalation
  tests/test_resolve.py
access_path_ai/
  models/ai.py               all Gemini code
  models/partner.py          staged suggestions and approval
  static/src/js/             voice input widget
access_path_demo/
  models/sample_data.py      Dubai sample data loader
```

---

## Limitations

- External providers always show "call to confirm"; AccessPath cannot see their calendars.
- Find Another Date counts only the hospital's own resources.
- Voice input needs Chrome or Edge (browser speech recognition).
- The Gemini free tier has a daily quota; use synthetic data only on the free tier.
- AccessPath supports accountability; it does not by itself make a hospital compliant with any privacy or accessibility law.

## Business model

Hospitals and clinic groups already running Odoo install AccessPath as an app: a yearly licence per hospital or site, setup services (departments, resources, need types), and a premium tier with the AI features and analytics.

## Licence

LGPL-3, like Odoo Community.
