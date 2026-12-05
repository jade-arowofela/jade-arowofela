# RAID Log

## Project: Appointment Booking and Client Follow-Up Improvement

**Organisation:** Northstar Client Services (Fictional)  
**Project Coordinator:** Omojadesola Arowofela  
**Project Sponsor:** Head of Operations  
**Version:** 1.0  
**Status:** Draft for review and approval  
**Review cadence:** Weekly, with urgent escalation as required

> **Portfolio note:** Northstar Client Services, its personnel roles, risks and project details are fictional and illustrative. No confidential employer or client information is included.

## 1. Purpose

This RAID Log records and monitors the project's **Risks, Assumptions, Issues and Dependencies**. It supports proactive project control by making uncertainties, current problems, planning conditions and external relationships visible to the project team.

The Project Coordinator maintains the log, coordinates updates and escalates matters according to the project's governance arrangements. Named role owners are accountable for carrying out assigned response actions.

## 2. Rating methodology

### Probability

| Score | Rating | Definition |
|---:|---|---|
| 1 | Very low | Unlikely to occur |
| 2 | Low | Could occur, but not expected |
| 3 | Medium | A realistic possibility |
| 4 | High | Likely to occur |
| 5 | Very high | Expected or already emerging |

### Impact

| Score | Rating | Definition |
|---:|---|---|
| 1 | Very low | Negligible effect on delivery |
| 2 | Low | Manageable within normal team activity |
| 3 | Medium | Requires corrective action or local replanning |
| 4 | High | Material impact on a milestone, cost, scope or quality |
| 5 | Very high | Threatens project objectives, approval or completion |

**Risk score = Probability × Impact**

| Score | Rating | Response |
|---:|---|---|
| 1–4 | Low | Monitor and manage within the workstream |
| 5–9 | Medium | Assign mitigation and review regularly |
| 10–16 | High | Active management and prompt escalation to project leadership |
| 17–25 | Critical | Immediate escalation and documented response decision |

Scores are illustrative initial assessments. The project team must validate them using current evidence and the organisation's risk appetite.

## 3. Risks

A risk is an uncertain event that, if it occurs, could affect project objectives.

| ID | Risk description and potential impact | Probability | Impact | Score / rating | Mitigation / response | Contingency / trigger | Owner | Status |
|---|---|---:|---:|---|---|---|---|---|
| R01 | IT technical setup may not be completed by the end of Week 5, leaving insufficient time for integrated testing and acceptance in Week 6 | 4 | 5 | 20 / Critical | Agree detailed IT plan, confirm resource capacity, obtain progress checkpoints and identify blockers early | Escalate immediately if forecast completion moves beyond Week 5; present feasible recovery and scope options to sponsor | IT Support Lead | Open |
| R02 | Requirements may be incomplete or misunderstood, causing rework during development | 3 | 4 | 12 / High | Hold requirements workshops, document acceptance criteria and obtain formal validation | Reassess schedule and change impact if material gaps emerge after design approval | Operations Lead | Open |
| R03 | Scope may expand through additional feature requests, putting the six-week deadline at risk | 4 | 4 | 16 / High | Maintain scope baseline, log change requests and assess impact before approval | Defer or reject non-essential changes through authorised change control | Project Sponsor | Open |
| R04 | Key team members may have limited availability, delaying design, build or testing | 3 | 4 | 12 / High | Confirm resource commitments and deputies; review capacity at planning checkpoints | Resequence independent work or request approved additional capacity | Project Coordinator | Open |
| R05 | Dashboard calculations or source data may be inaccurate, reducing confidence in reporting | 3 | 4 | 12 / High | Agree KPI definitions, use controlled test data and reconcile calculations during QA | Block acceptance of affected reporting until defects are corrected and retested | Reporting Analyst | Open |
| R06 | Users may not adopt the new tracker and follow-up process consistently | 3 | 3 | 9 / Medium | Involve user representatives in design, prepare clear SOP and deliver practical training | Provide additional coaching and targeted support after rollout | Operations Lead | Open |
| R07 | Unauthorised access or inappropriate handling of client information may occur during development or testing | 2 | 5 | 10 / High | Use synthetic test data, apply least-privilege access and follow approved information security controls | Stop affected activity, report through the appropriate security process and follow incident procedures | IT Support Lead | Open |
| R08 | Insufficient time may be available to resolve defects and complete UAT before the deadline | 4 | 5 | 20 / Critical | Prepare test cases early, agree defect priorities and reserve Week 6 for testing and acceptance | Escalate unresolved critical defects; seek a formal decision on delivery date or scope rather than bypassing QA | Operations Lead | Open |

## 4. Assumptions

An assumption is a planning condition treated as true until it is confirmed. Assumptions should be validated because an incorrect assumption can create a risk or issue.

| ID | Assumption | Validation method | Owner | Review point | Status |
|---|---|---|---|---|---|
| A01 | Sponsor and relevant approvers will be available to make timely decisions | Confirm decision-makers and approval turnaround at kick-off | Project Coordinator | Week 1 | To validate |
| A02 | Operations users will be available for requirements workshops and UAT | Obtain availability and named user representatives | Operations Lead | Weeks 1–2 | To validate |
| A03 | Required IT resources can support technical setup through Week 5 | Obtain resource confirmation and delivery plan from IT | IT Support Lead | Week 1; monitor weekly | To validate |
| A04 | The selected tools can meet approved functional requirements without major custom software development | Confirm technical feasibility during design | IT Support Lead | Week 2 | To validate |
| A05 | Synthetic or otherwise authorised test data will be available for testing | Confirm data source, approval and access arrangements | Operations Lead | Before testing | To validate |
| A06 | The six-week deadline and agreed scope remain the governing planning constraints | Confirm baseline approval and change-control authority | Project Sponsor | At baseline approval | To validate |

## 5. Issues

An issue is a current problem requiring action. The entries below distinguish the known delivery constraint in the scenario from issues that may arise during execution.

| ID | Issue and impact | Priority | Immediate action | Owner | Escalation route | Status |
|---|---|---|---|---|---|---|
| I01 | The six-week plan has a constrained IT readiness window: technical work is not expected to finish before the end of Week 5, leaving integrated testing in Week 6 | High | Confirm detailed completion forecast, outstanding tasks, blockers and readiness evidence; prepare testing in parallel where safe | IT Support Lead | Project Coordinator to Project Manager / Sponsor if readiness is threatened | Open — scenario constraint |
| I02 | No confirmed defect is recorded at the time this draft log is prepared | Not applicable | Create an issue entry only if a defect is actually identified during testing | Relevant workstream owner | Project Coordinator, then governance route as required | Not raised |

**Important:** I01 is a known schedule constraint from the training scenario. R01 and R08 capture the uncertain consequences if the constraint worsens or consumes the testing window. If technical work is forecast to finish after the agreed Week 5 gate, update the issue record with the actual forecast and impact.

## 6. Dependencies

A dependency describes a relationship in which one activity, decision, deliverable or external input relies on another.

| ID | Dependency | Dependent work | Required by | Dependency owner | Monitoring / control | Status |
|---|---|---|---|---|---|---|
| D01 | Project authorisation and scope confirmation | Requirements and process analysis | Week 1 | Project Sponsor | Confirm signed charter and scope | Open |
| D02 | Approved requirements | Solution design | Week 2 | Operations Lead | Track requirements approval | Open |
| D03 | Approved solution designs | Tracker, register, dashboard and SOP development | Week 3 | Operations Lead | Record design approval before build | Open |
| D04 | Completed tools and test cases | Integrated functional testing | Week 6 | Operations Analyst / Reporting Analyst | Monitor build completion and test readiness | Open |
| D05 | IT technical setup, access and environment readiness | Integrated testing | End of Week 5 | IT Support Lead | Weekly progress checks and formal readiness confirmation | Open |
| D06 | Successful functional testing and defect disposition | User acceptance testing | Week 6 | Operations Lead | Confirm test evidence and critical defect status | Open |
| D07 | UAT completion and acceptance approval | Deployment and operational handover | Week 6 | Project Sponsor / Operations Lead | Record acceptance decision before release | Open |
| D08 | Training materials and approved SOP | User training and adoption | Week 6 | Training Lead | Review materials against accepted tools and process | Open |

## 7. Escalation and review protocol

1. **Identify:** Record the risk, assumption, issue or dependency using a unique ID.
2. **Assess:** Describe its cause, potential or actual impact, urgency and relationship to project objectives.
3. **Assign:** Give each entry one accountable owner and a clear next action.
4. **Respond:** Agree mitigation, corrective action, contingency or decision required.
5. **Monitor:** Review status, due dates, triggers and residual exposure at project checkpoints.
6. **Escalate:** Raise matters promptly when they exceed the owner's authority, threaten a milestone, require additional resources or need a scope, budget or baseline decision.
7. **Close:** Record evidence that the issue is resolved, risk is no longer relevant, assumption is validated or dependency is satisfied.

### Suggested review cadence

- Review high and critical risks at least weekly, and more frequently where the trigger is near.
- Review open issues at each project progress meeting.
- Validate assumptions at the point they are needed for a decision or downstream activity.
- Check dependencies when updating the project schedule and before dependent work begins.
- Escalate critical threats immediately; do not wait for the next routine meeting.

## 8. RAID log governance

- The Project Coordinator maintains the master log and ensures updates are recorded.
- Each owner provides accurate status updates and completes agreed actions.
- Risk ratings and priorities are reviewed when circumstances or evidence change.
- A risk that occurs should be assessed and, where appropriate, transferred into the Issues section with a link to its original risk ID.
- Dependencies should also be reflected in the project schedule; the RAID log does not replace schedule logic.
- The sponsor or authorised governance body approves material changes to scope, deadline, budget or acceptance criteria.
- Testing and acceptance controls must not be bypassed to conceal schedule pressure.

## 9. Next planning step

Use the RAID Log alongside the project schedule and status report. The next useful control document is a Stakeholder Register and Communication Plan, identifying who needs information, what they need, when they need it and who is responsible for communicating it.

**Document status:** Draft for review and approval.
