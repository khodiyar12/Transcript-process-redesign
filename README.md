# Redesigning a University Transcript Request Process

**BPMN 2.0 process analysis and an executable redesign in Camunda 8**

---

## 1. Problem

At the college studied (an Indian engineering college; name withheld), getting an official transcript means:

1. writing a paper letter to the Controller of Examinations (CoE),
2. getting it reviewed and signed by the Head of Department (HOD),
3. paying the fee (cash, UPI or bank transfer), and then
4. carrying the letter to the CoE office in person.

The CoE office itself is quick: it issues the transcript by email and as a hard copy on the same working day. **The delay and unpredictability come before that.** Many students commute long distances (about 50 km each way in the case studied), and none can know in advance whether the HOD will be available:

| HOD situation when the student arrives | Time to get the letter signed |
|---|---|
| Available | About 1 hour |
| In a meeting or teaching | Up to 6 hours, or the next day |
| On leave | Up to 3–4 working days |

So the same request can take **a single day or close to a week**, and a commuting student may have to make another long round trip. Each request is for **one copy**, at a flat fee of about **₹1,000**.

**Goal:** make the process predictable and remove trips that add no value, while keeping the HOD's approval and the CoE's checks.

---

## 2. Method

> This project is based on **first-hand experience of the process (2026)** and on the standard procedure that every student at the college follows. It is not a formal survey; all times are as experienced or observed. The institution is not named, and no personal data is included.

| Step | What I did |
|---|---|
| Scoping | Defined the start (transcript needed), the end (transcript received) and the actors: Student, HOD, CoE office |
| Discovery | Documented the steps, waiting times and failure points from a real request |
| AS-IS modelling | Mapped the current process in BPMN 2.0 using Camunda Desktop Modeler |
| Analysis | Identified pain points, Lean waste types and root causes |
| TO-BE design | Applied process redesign heuristics: self-service, error prevention, automation, SLA escalation, notifications |
| Prototype | Built the TO-BE as an executable Camunda 8 process with forms and a DMN decision table, deployed it locally on Camunda 8 Run, and tested it end to end |

---

## 3. AS-IS process

![AS-IS process](images/as-is.png)

**Lanes:** Student · HOD · CoE office

**Flow:**

1. The student writes a request letter to the CoE and travels to college.
2. The student finds the HOD, and waits if the HOD is in a meeting, in class or on leave.
3. The HOD reviews and signs the letter.
4. The student pays the fee (cash, UPI or bank transfer).
5. The student takes the letter to the CoE office, where it is reviewed (up to about 3 hours).
6. *Registration number valid?* If not, the CoE asks the student to correct it on the same letter.
7. The CoE issues the transcript the same working day: an email soft copy and a hard copy handed over.

### Key pain points

| # | Pain point | Evidence | Waste type | Root cause |
|---|---|---|---|---|
| 1 | HOD sign-off takes anywhere from 1 hour to 3–4 working days | First-hand experience | Waiting | Approval needs the HOD in person; no backup approver |
| 2 | Student cannot know in advance whether the HOD is available | First-hand experience | Waiting, motion | No way to check availability or submit remotely |
| 3 | Student must travel to college (about 50 km each way in the case studied), possibly more than once | First-hand experience | Transport, motion | Paper letter must be carried and signed physically |
| 4 | Student waits on campus up to about 3 hours for CoE review | First-hand experience | Waiting | Review only starts when the letter arrives physically |
| 5 | Letter sent back if the registration number is invalid | First-hand experience (uncommon) | Defects / rework | Registration number is checked only at the end, by hand |

**Total time:** from about 1 working day (HOD available) to about 4–5 working days (HOD on leave), plus travel. The actual work on the request (writing, signing, checking, issuing) takes only a few hours of that.

---

## 4. TO-BE process

![TO-BE process](images/to-be.png)

**Lanes:** Student (via portal) · HOD · Portal (automated) · CoE office

| Change | BPMN element | Redesign heuristic | Pain point fixed |
|---|---|---|---|
| Online request form replaces the paper letter; the registration number is validated when submitted | User task + Camunda Form | Self-service, error prevention | 3, 5 |
| HOD approves digitally from anywhere (phone or laptop), so a meeting or class no longer means a wasted trip; if the request is sent back, the student edits the same request | User task + exclusive gateway | Self-service, task elimination | 1, 2 |
| Fee paid online inside the portal and verified automatically | User task + script task (FEEL) | Automation | 3, 4 |
| Fee and processing time come from a rules table | Business rule task → DMN | Automation | n/a |
| CoE prepares the transcript as soon as the request is approved and paid | User task | Parallel to student's travel | 4 |
| If the CoE has not finished by the due date, the CoE head is alerted while work continues | Non-interrupting timer boundary event | SLA escalation | 2 |
| Soft copy emailed with a "ready for pickup" alert | Script task | Notification | 2, 3 |
| Student travels only once, when the transcript is ready | User task | Fewer trips | 3 |

---

## 5. Results (estimated)

| KPI | AS-IS (first-hand experience) | TO-BE (estimate) | Assumption |
|---|---|---|---|
| Time to HOD approval | 1 hour – 3–4 working days | Same day in most cases | HOD approves online between meetings or classes; approval still waits if the HOD is on leave |
| Total time to transcript | ~1 – 5 working days | ~1 working day in most cases | CoE keeps its same-day issue; HOD leave remains a risk (see next steps) |
| Trips to college | 1 or more (~100 km round trip each in the case studied) | 1 planned trip, only for pickup | Request, approval and payment online |
| On-campus waiting at the CoE | Up to ~3 hours | ~0 | CoE prepares before the student arrives |
| Rework for an invalid registration number | Possible, fixed at the counter | Caught at submission | Form validation |

These are estimates from first-hand experience and the stated assumptions, not measured results.

---

## 6. Executable prototype (Camunda 8)

The TO-BE model was deployed to a local Camunda 8 Run cluster and run end to end in Tasklist and Operate.

| Completed process instance | Instance history |
|---|---|
| ![Operate](images/operate-completed.png) | ![History](images/instance-history.png) |

**DMN fee rules and decision evaluations**

![DMN](images/dmn-evaluation.png)

**Tested paths**

- [x] Happy path: submit → HOD approves → pay → auto-verify → confirm → prepare and sign → email and pickup alert → collect
- [x] Escalation: due-date timer fired and created the "Alert CoE head about overdue request" task
- [ ] HOD sends the request back → student updates → approved
- [ ] Payment fails verification → student pays again

**Technical components**

| File | Purpose |
|---|---|
| `models/as-is.bpmn` | Current process (descriptive model) |
| `models/to-be.bpmn` | Redesigned process (executable, Camunda 8) |
| `models/fee-rules.dmn` | Decision table: fee and processing time |
| `models/transcript-request.form` | Student request form (name, registration number, department, phone, email) |
| `models/hod-approval.form` | HOD approve / send back |
| `models/payment.form` | Payment mode and transaction reference |

**Run it yourself**

1. Install the Camunda CLI (`npm install -g @camunda8/cli`) and run `c8ctl setup` to start a local cluster.
2. Open the files in Camunda Desktop Modeler and deploy them in this order: forms → DMN → BPMN (target: Self-Managed, `http://localhost:8080/v2`, no authentication).
3. Start an instance, complete the tasks in Tasklist (`localhost:8080/tasklist`), and follow the instance in Operate (`localhost:8080/operate`). Login: `demo` / `demo`.

---

## 7. Limitations and assumptions

- The analysis is based on **one student's first-hand experience** and the standard procedure, not a formal survey. Times vary with the HOD's schedule.
- TO-BE figures are **estimates**, not measured results.
- Payment verification, registration number validation and email are **simulated**; there is no real payment gateway, student database or email service.
- The fee (about ₹1,000, one copy per request) is approximate; the DMN table is illustrative, not an official fee list.
- The escalation timer uses a short duration for testing; in production it would use the processing time from the DMN table.
- The TO-BE does not yet cover the HOD being on leave: approval still waits for the HOD (see next steps).

---

## 8. What I'd do next

- Validate the findings with a short survey of students and a conversation with examination office staff.
- Add an **alternate approver**: if the HOD has not approved within 24 hours (for example, on leave), route the request to a deputy. This removes the remaining worst case of 3–4 working days.
- Write a full **requirements pack** for a "Document Request & Tracking Portal": user stories, acceptance criteria, wireframes and a traceability matrix back to these pain points.
- Build a **project plan** to deliver it: WBS, critical path, risk register and budget.

---

## 9. Repository structure

```
├── README.md
├── models/      BPMN, DMN and form files (open in Camunda Desktop Modeler)
├── images/      Diagrams and prototype screenshots
├── analysis/    Pain points and KPI comparison
└── docs/        One-page case study
```

---

**Skills shown:** process mapping (BPMN 2.0) · pain-point and root-cause analysis · process redesign · decision modelling (DMN) · workflow automation (Camunda 8, FEEL) · KPI definition

*Author: Shivam Shukla · B.E. Computer Science and Engineering (2026) · [LinkedIn URL] · [Notion portfolio URL]*
