# Project Schedule and Gantt Overview

## Project: Appointment Booking and Client Follow-Up Improvement

**Organisation:** Northstar Client Services (Fictional)  
**Project Coordinator:** Omojadesola Arowofela  
**Project Sponsor:** Head of Operations  
**Schedule version:** 1.0  
**Planning basis:** Six-week delivery window; five working days per week  
**Status:** Illustrative baseline for review and approval

> **Portfolio note:** Northstar Client Services, its people, dates, estimates, and project details are fictional and illustrative. This schedule is a training example, not a record of actual employer work.

## 1. Schedule objective and assumptions

This schedule converts the approved WBS into a time-phased delivery plan. It assumes:

- The sponsor has approved a six-week deadline.
- A working week contains five working days.
- Project roles and resource availability will be confirmed at mobilisation.
- IT technical setup and environment readiness are required before integrated testing can begin.
- IT work starts after project authorisation and is planned to finish by the end of Week 5.
- Tracker, follow-up register, dashboard, SOP, test preparation and training materials can be developed while IT completes the technical prerequisites, provided the work does not depend on the unavailable environment.
- Integrated testing, defect resolution, user acceptance and release approval take place in Week 6.
- There is very limited schedule contingency. The coordinator must escalate forecast slippage early rather than assume the deadline can still be met.

Actual calendar dates should be added only after the project start date, working calendar, holidays and resource availability are confirmed.

## 2. Activity schedule

Durations are estimates in working days. Week allocations are planning windows, not exact calendar dates.

| ID | Activity | WBS reference | Duration | Planned window | Predecessor(s) | Responsible role |
|---|---|---|---:|---|---|---|
| A01 | Confirm objectives, scope and project authorisation | 1.1–1.5 | 2 days | Week 1 | — | Sponsor / Project Coordinator |
| A02 | Kick-off and stakeholder mobilisation | 1.2, 1.6 | 1 day | Week 1 | A01 | Project Coordinator |
| A03 | Review booking and follow-up processes; consult users | 2.1–2.4 | 4 days | Week 1 | A02 | Operations Analyst |
| A04 | Document, validate and approve requirements | 2.5–2.6 | 2 days | Week 2 | A03 | Operations Lead |
| A05 | Design tracker, follow-up register, dashboard and SOP | 3.1–3.7 | 4 days | Week 2 | A04 | Operations Analyst / Reporting Analyst |
| A06 | Approve solution design pack | 3.8 | 1 day | Week 2 | A05 | Operations Lead |
| A07 | Build and configure tracker, follow-up register, dashboard and SOP | 4.1–4.7 | 8 days | Weeks 3–4 | A06 | Operations Analyst / Reporting Analyst |
| A08 | IT technical setup, access and test environment readiness | 5.2 | 23 days | Weeks 1–5 | A01 | IT Support Lead |
| A09 | Prepare test scenarios, test cases and expected results | 5.1 | 3 days | Weeks 4–5 | A04, A06 | Operations Analyst |
| A10 | Prepare training materials and implementation approach | 6.1–6.2 | 3 days | Week 5 | A06, A07 | Training Lead / Project Coordinator |
| A11 | Internal review and readiness checks for project deliverables | 4.8 | 1 day | Week 5 | A07 | Project Coordinator |
| M01 | Technical environment readiness gate | 5.2 | Milestone | End of Week 5 | A08 | IT Support Lead |
| A12 | Integrated functional testing of tracker, register and dashboard | 5.3–5.5 | 2 days | Week 6 | A07, A08, A09, A11, M01 | Operations Analyst / Reporting Analyst |
| A13 | Resolve priority defects and retest | 5.6 | 1 day | Week 6 | A12 | Relevant workstream owners |
| A14 | User acceptance testing | 5.7 | 1 day | Week 6 | A13 | Operations Lead / User Representatives |
| M02 | Formal deliverable acceptance | 5.8 | Milestone | Week 6 | A14 | Sponsor / delegated approver |
| A15 | Deploy tools, deliver user briefing and hand over support | 6.3–6.6, 7.5 | 1 day | Week 6 | M02, A10 | Operations Lead / IT / Training Lead |
| A16 | Confirm outcomes, lessons learned and project closure | 7.1–7.7 | 1 day | Week 6 | A15 | Project Coordinator / Sponsor |

**Scheduling note:** Some work packages have been grouped into schedule activities for planning purposes. The detailed task plan should further decompose them where separate owners, estimates or dependencies are needed.

## 3. High-level Gantt view

Legend: **■** planned work; **◆** milestone; blank = no planned activity.

| Activity | W1 | W2 | W3 | W4 | W5 | W6 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Authorisation and kick-off | ■ | | | | | |
| Process review and consultation | ■ | | | | | |
| Requirements | | ■ | | | | |
| Solution design and approval | | ■ | | | | |
| Build and configure deliverables | | | ■ | ■ | | |
| IT setup and environment readiness | ■ | ■ | ■ | ■ | ■◆ | |
| Test preparation | | | | ■ | ■ | |
| Training and implementation preparation | | | | | ■ | |
| Internal review | | | | | ■ | |
| Integrated testing | | | | | | ■ |
| Defect resolution and retest | | | | | | ■ |
| User acceptance testing | | | | | | ■ |
| Formal acceptance | | | | | | ◆ |
| Deployment, training and handover | | | | | | ■ |
| Closure and lessons learned | | | | | | ■ |

## 4. Key milestones and control gates

| Milestone | Target | Evidence required | Approval / owner |
|---|---|---|---|
| Project authorised | Week 1 | Approved charter and scope | Sponsor |
| Requirements approved | Week 2 | Validated requirements | Operations Lead |
| Solution design approved | Week 2 | Approved design pack | Operations Lead |
| Deliverables ready for testing | Week 5 | Completed tools and internal review record | Project Coordinator / workstream owners |
| Technical environment ready | End of Week 5 | IT readiness confirmation | IT Support Lead |
| User acceptance completed | Week 6 | UAT results and issue disposition | Operations Lead |
| Deliverables accepted | Week 6 | Recorded approval against acceptance criteria | Sponsor / delegated approver |
| Handover and closure | End of Week 6 | Handover pack and closure record | Operations Lead / Sponsor |

## 5. Dependency and critical-path analysis

The most schedule-sensitive dependency is the technical readiness gate:

**IT technical setup → environment readiness → integrated testing → defect resolution and retest → UAT → formal acceptance → deployment.**

Integrated testing cannot start until the environment is ready and the tools and test cases are available. The IT workstream therefore needs close monitoring because a delay can directly consume the time reserved for testing and acceptance.

The sequence above is a **provisional critical-path candidate**, not a mathematically confirmed critical path. The project coordinator must calculate the critical path after confirming exact activity-level logic, working calendars, resource constraints and durations in a scheduling tool.

### Float and schedule contingency

- Float is the amount of time an activity can slip without delaying a defined successor or project milestone.
- The IT readiness milestone has little or no usable contingency against the Week 6 test window.
- Any forecast delay to IT readiness should be treated as an urgent schedule threat.
- Do not assume that testing can be shortened or bypassed to protect the finish date.

## 6. Schedule monitoring and control

The Project Coordinator should:

1. Obtain progress updates from each workstream owner at an agreed frequency.
2. Compare actual start and finish dates against the approved baseline.
3. Track remaining duration and forecast finish dates, not just percentage complete.
4. Monitor predecessor activities and external dependencies, particularly IT readiness.
5. Record slippage, impact, corrective actions, owners and due dates in the action and RAID logs.
6. Escalate forecast milestone or critical-path impact to the Project Manager or Sponsor promptly.
7. Assess recovery options, such as resequencing independent tasks, adding approved resources, or reducing lower-priority scope through formal change control.
8. Preserve test coverage, acceptance criteria and required approvals.
9. Submit any proposed baseline change for approval through project governance.

### Early warning triggers

| Trigger | Required response |
|---|---|
| IT reports a forecast finish after the end of Week 5 | Escalate immediately with impact analysis and recovery options |
| Design approval is delayed | Reforecast build start and downstream milestones |
| Build is incomplete at the internal review gate | Prioritise outstanding work and assess Week 6 test readiness |
| Critical defects remain after retesting | Escalate release risk; do not treat the deliverable as accepted |
| UAT cannot be completed successfully | Present options and impacts to the sponsor; seek a governed decision |

## 7. Schedule recovery options

Any recovery action must be assessed for feasibility, cost, quality and risk before implementation.

- **Fast-tracking:** Overlap activities only where dependencies and quality controls permit. For example, prepare test cases while development is underway.
- **Crashing:** Add approved resources to selected schedule activities where onboarding and coordination costs do not outweigh the time saved.
- **Resequencing:** Complete independent documentation, training preparation and communications while waiting for technical readiness.
- **Scope prioritisation:** Defer lower-priority features only with sponsor approval and documented impact assessment.
- **Escalation:** Raise unresolved resource or technical constraints early enough for the sponsor to make a decision.

Testing, UAT and formal acceptance must not be silently removed to create the appearance of an on-time delivery.

## 8. Schedule governance

The schedule becomes the approved schedule baseline only after review and approval by the appropriate project authority. Updates to actual progress should be recorded separately from approved baseline changes.

The Project Coordinator maintains the schedule, coordinates updates, analyses variances and recommends actions. The Project Manager or Sponsor, according to the governance arrangements, approves material changes to the baseline, scope or delivery commitment.

## 9. Next planning step

Use this schedule to develop a RAID log and resource plan, then maintain regular schedule updates against the approved baseline.

**Document status:** Draft for review and approval.
