# 18. Project Scheduling, Critical Path Analysis and Dependencies

> **Portfolio scenario:** Northstar Client Services is a fictional organisation improving appointment booking and client follow-up. All activity durations, dates, dependencies, calculations and outcomes in this document are illustrative training data, not actual project results.

## 1. Learning objectives

By the end of this lesson, you should be able to:

- Break project scope into manageable activities using a Work Breakdown Structure (WBS).
- Sequence activities using logical dependencies.
- Understand predecessors and successors.
- Estimate activity durations and identify milestones.
- Build and interpret a Gantt chart.
- Explain the Critical Path Method (CPM).
- Calculate early dates, late dates and float for a simple network.
- Identify schedule risks and delays.
- Explain schedule compression techniques.
- Monitor a schedule against an approved baseline.

## 2. What is project scheduling?

Project scheduling is the process of identifying project activities, estimating their durations, sequencing the work, assigning resources and establishing start and finish dates.

A project schedule helps the team answer:

| Question | What the schedule tells you |
|---|---|
| What needs to be done? | Activities and deliverables |
| Who is responsible? | Activity owners and resources |
| When should it happen? | Planned start and finish dates |
| What must happen first? | Dependencies |
| What could delay completion? | Critical activities and risks |
| Are we on track? | Actual progress compared with baseline |

**Important distinction:**
- A project plan describes how the project will be managed and delivered.
- A project schedule focuses on the timing, sequence and duration of project work.

## 3. Create a Work Breakdown Structure (WBS)

A Work Breakdown Structure breaks the project scope into smaller, manageable components.

An illustrative Northstar WBS:

| WBS ID | Work package | Example activities |
|---|---|---|
| 1.0 | Project initiation | Charter, stakeholders, initial risks |
| 2.0 | Requirements | Interviews, process review, requirements |
| 3.0 | Solution design | Tracker design, workflow design |
| 4.0 | Development | Tracker configuration, dashboard |
| 5.0 | Testing | Test cases, defect resolution, acceptance |
| 6.0 | Implementation | Training, rollout, communications |
| 7.0 | Closure | Handover, lessons learned, review |

A WBS organises the scope; it does not by itself establish the sequence or dates. Those are developed during scheduling.

### Work package versus activity

A work package is a manageable component of scope. An activity is a piece of work that can be sequenced, estimated and assigned. Break work down far enough to estimate and monitor it meaningfully, but avoid creating unnecessary administrative detail.

## 4. Identify and sequence activities

Once the work is decomposed, identify the activities needed to produce each deliverable.

An activity list should include:

- Unique activity ID.
- Activity name and description.
- Owner or responsible role.
- Duration estimate and assumptions.
- Predecessor and successor relationships.
- Planned start and finish.
- Milestone or deliverable.
- Status and progress.

### Predecessors and successors

A **predecessor** is an activity that logically comes before another activity. A **successor** follows it.

Example:

- Requirements gathering is a predecessor to solution design.
- Solution design is a predecessor to tracker configuration.
- Tracker configuration is a predecessor to testing.

A dependency should reflect a real operational or technical relationship, not simply a preference for doing tasks in a particular order.

## 5. Understand the four dependency types

| Dependency | Meaning | Example |
|---|---|---|
| Finish-to-Start (FS) | Successor starts after predecessor finishes | Testing starts after configuration is complete |
| Start-to-Start (SS) | Successor starts after predecessor starts | Draft training material starts after design work begins |
| Finish-to-Finish (FF) | Successor cannot finish until predecessor finishes | Final documentation cannot be completed until final testing results are available |
| Start-to-Finish (SF) | Successor cannot finish until predecessor starts | A rare shift-handover arrangement |

Finish-to-Start is the most common relationship in many project schedules.

Dependencies can also be classified by their reason:
- **Mandatory:** Required by the nature of the work, law, contract or technical constraint.
- **Discretionary:** Preferred sequencing chosen by the team.
- **External:** Depends on an outside party or event.
- **Internal:** Exists between activities within the project team's control.

### Leads and lags

- **Lag:** A planned waiting period between linked activities. Example: allow two working days after a deployment before a scheduled review.
- **Lead:** Allows a successor to begin before the predecessor is fully complete, where partial overlap is genuinely possible.

Use leads and lags transparently. Do not use them to hide unrealistic sequencing.

## 6. Estimate activity durations

Duration is the time required to complete an activity, usually expressed in working days or weeks. It is not the same as effort.

- **Effort:** Amount of work, such as 16 person-hours.
- **Duration:** Elapsed working time, such as two days.
- **Elapsed time:** Calendar time, which may include weekends or holidays.

Common estimating methods:

1. **Expert judgement:** Ask experienced people familiar with the work.
2. **Analogous estimating:** Compare with a similar completed activity or project.
3. **Parametric estimating:** Use a measurable rate, such as records processed per hour.
4. **Bottom-up estimating:** Estimate detailed tasks and aggregate them.
5. **Three-point estimating:** Use optimistic, most likely and pessimistic estimates.

A common three-point estimate is the PERT weighted average:

`Expected\ duration = (O + 4M + P) / 6`

Where:
- O = optimistic estimate.
- M = most likely estimate.
- P = pessimistic estimate.

**Illustrative example:** O = 2 days, M = 4 days, P = 8 days.

Expected duration = (2 + 4 × 4 + 8) / 6 = 4.33 days.

This is an estimate, not a guaranteed delivery date. State assumptions, resource availability and calendar constraints.

## 7. Build an illustrative activity schedule

The following simplified Northstar schedule uses working-day durations and Finish-to-Start dependencies unless otherwise stated.

| ID | Activity | Duration (working days) | Predecessor |
|---|---|---:|---|
| A | Confirm requirements | 3 | — |
| B | Design process and tracker | 2 | A |
| C | Configure appointment tracker | 4 | B |
| D | Build reporting dashboard | 3 | B |
| E | Test tracker and dashboard | 2 | C, D |
| F | Prepare and deliver user training | 2 | E |
| G | Implement solution | 1 | F |
| H | Handover and close project | 1 | G |

This schedule is a simplified network exercise. Real schedules should include the full scope, resource calendars, review time, approvals, procurement lead times and other constraints.

## 8. Understand Gantt charts

A Gantt chart is a time-based view of project activities. It displays planned activity durations as horizontal bars against a calendar.

It can show:
- Activity names and owners.
- Planned start and finish dates.
- Duration.
- Dependencies and milestones.
- Progress and actual dates.
- Baseline compared with current forecast.

### Simplified illustrative Gantt view

| Activity | Days 1–3 | Days 4–5 | Days 6–9 | Days 10–11 | Days 12–13 | Day 14 | Day 15 |
|---|---|---|---|---|---|---|---|
| Confirm requirements | ■ | | | | | | |
| Design process and tracker | | ■ | | | | | |
| Configure tracker | | | ■ | | | | |
| Build dashboard | | | ■ (3 days) | | | | |
| Test solution | | | | ■ | | | |
| User training | | | | | ■ | | |
| Implement solution | | | | | | ■ | |
| Handover and close | | | | | | | ■ |

The dashboard activity finishes one working day before tracker configuration in this example, so testing waits for the tracker. A Gantt chart is useful for communicating the schedule, while a network diagram helps explain the logic and critical path.

## 9. Understand the Critical Path Method (CPM)

The Critical Path Method identifies the longest-duration path through a network of dependent activities. It determines the earliest possible project completion date, based on the schedule logic and assumptions.

Activities on the critical path have zero total float in a standard CPM calculation. A delay to a critical activity can delay the project completion date unless the schedule is changed or recovery action is successful.

### Northstar network logic

- A → B
- B → C and D (these run in parallel)
- C and D → E
- E → F → G → H

There are two main paths:

**Path 1:** A → B → C → E → F → G → H  
3 + 2 + 4 + 2 + 2 + 1 + 1 = **15 working days**

**Path 2:** A → B → D → E → F → G → H  
3 + 2 + 3 + 2 + 2 + 1 + 1 = **14 working days**

The critical path is Path 1, at 15 working days.

### Forward pass: earliest dates

The forward pass calculates:
- **ES (Early Start):** Earliest an activity can start.
- **EF (Early Finish):** Earliest an activity can finish.

For this example, Day 0 is the schedule start point and durations are working days.

| Activity | Duration | ES | EF |
|---|---:|---:|---:|
| A | 3 | 0 | 3 |
| B | 2 | 3 | 5 |
| C | 4 | 5 | 9 |
| D | 3 | 5 | 8 |
| E | 2 | 9 | 11 |
| F | 2 | 11 | 13 |
| G | 1 | 13 | 14 |
| H | 1 | 14 | 15 |

For activities with multiple predecessors, the successor's earliest start is the latest early finish among those predecessors. E must wait for both C and D, so it starts at Day 9.

### Backward pass: latest dates

The backward pass calculates:
- **LF (Late Finish):** Latest an activity can finish without delaying the project.
- **LS (Late Start):** Latest an activity can start without delaying the project.

| Activity | Duration | LS | LF |
|---|---:|---:|---:|
| A | 3 | 0 | 3 |
| B | 2 | 3 | 5 |
| C | 4 | 5 | 9 |
| D | 3 | 6 | 9 |
| E | 2 | 9 | 11 |
| F | 2 | 11 | 13 |
| G | 1 | 13 | 14 |
| H | 1 | 14 | 15 |

For activities with multiple successors, the latest finish is constrained by the earliest late start among those successors.

### Calculate float

Total float is the amount of time an activity can be delayed without delaying the project completion date, based on the network logic.

`Total Float = LS - ES`

It can also be calculated as LF − EF.

| Activity | ES | LS | Total float | Critical? |
|---|---:|---:|---:|---|
| A | 0 | 0 | 0 | Yes |
| B | 3 | 3 | 0 | Yes |
| C | 5 | 5 | 0 | Yes |
| D | 5 | 6 | 1 | No |
| E | 9 | 9 | 0 | Yes |
| F | 11 | 11 | 0 | Yes |
| G | 13 | 13 | 0 | Yes |
| H | 14 | 14 | 0 | Yes |

The dashboard activity (D) has one working day of total float in this simplified network. The other activities form the critical path.

**Important:** Float is not automatically spare capacity. Resource constraints, calendars, imposed dates and changes in dependencies can affect the schedule. As work progresses, the critical path can change.

## 10. Understand milestones

A milestone is a significant point or event in a project, normally with zero duration.

Examples:
- Project charter approved.
- Requirements signed off.
- Tracker configuration completed.
- Testing accepted.
- Go-live authorised.
- Project closure approved.

Milestones help governance teams monitor important commitments. A milestone should have a clear definition of completion and an accountable owner.

## 11. Schedule baseline and schedule monitoring

The schedule baseline is the approved version of the schedule used to compare actual performance and forecast progress.

Once approved, it should not be silently overwritten when dates change.

Monitor:
- Baseline start and finish.
- Actual start and finish.
- Forecast start and finish.
- Percentage complete, using a defined measurement method.
- Milestone variance.
- Critical path and float.
- Dependencies and resource constraints.
- Recovery actions and decisions.

### Schedule variance

A simple date variance can be expressed as:

`Schedule variance (days) = Forecast finish date - Baseline finish date`

A positive result means the forecast finish is later than the baseline; a negative result means it is earlier. Use consistent date conventions and working calendars.

Example: baseline finish is Day 30; current forecast finish is Day 34. The project is forecast to finish four working days late.

Do not confuse this date-based variance with Earned Value Management's Schedule Variance (SV), which is calculated as EV − PV and is expressed in value terms.

## 12. Schedule compression techniques

When a project is forecast to finish late, the Project Manager may assess schedule compression options.

### Crashing

Crashing adds resources or cost to shorten activity duration.

Example:
- Assign an additional qualified configuration specialist.
- Use authorised overtime.
- Procure specialist support.

Potential disadvantages:
- Higher cost.
- More coordination.
- Diminishing returns.
- Quality or onboarding risks.

### Fast tracking

Fast tracking overlaps activities that were previously planned sequentially.

Example:
- Begin drafting training material while final documentation is being completed, provided the draft can be safely updated.

Potential disadvantages:
- Rework.
- Greater dependency risk.
- More coordination.
- Increased risk of using incomplete information.

Neither technique guarantees recovery. Recalculate the schedule and critical path after changes. Check quality, resources, risks and governance approval before changing the baseline.

## 13. Schedule dependencies and constraints in the Northstar case

Recall the Northstar scenario: the sponsor has compressed the approved eight-week schedule to six weeks, while technical work cannot finish before the end of Week 5 and tracker testing cannot begin until technical work is complete.

The Project Coordinator should:

1. Confirm the technical completion forecast with the IT Lead.
2. Validate the testing dependency and minimum testing duration.
3. Identify which downstream activities are affected.
4. Update the schedule forecast without changing the baseline prematurely.
5. Ask workstream leads for feasible sequencing or resource options.
6. Assess quality, training, operational readiness and risk impacts.
7. Prepare options and a recommendation for the Project Manager.
8. Escalate any forecast breach of agreed tolerance.
9. Record the authorised decision and update controlled records.

Do not assume the six-week deadline remains achievable simply because it is the sponsor's expectation. The schedule must be supported by realistic logic, estimates and resource availability.

## 14. Schedule management templates

### A. Activity register

| ID | Activity | Owner | Duration | Predecessor | Planned start | Planned finish | Status |
|---|---|---|---:|---|---|---|---|
| A01 | Confirm requirements | Business Analyst | 3 days | — | [Enter] | [Enter] | Not started |
| A02 | Design tracker | Operations Lead | 2 days | A01 | [Enter] | [Enter] | Not started |

### B. Milestone tracker

| Milestone | Baseline date | Forecast date | Actual date | Status | Owner |
|---|---|---|---|---|---|
| Requirements approved | [Enter] | [Enter] | [Enter] | [Enter] | [Enter] |
| Testing complete | [Enter] | [Enter] | [Enter] | [Enter] | [Enter] |
| Go-live authorised | [Enter] | [Enter] | [Enter] | [Enter] | [Enter] |

### C. Schedule risk log

| Risk ID | Risk | Cause | Schedule impact | Response | Owner |
|---|---|---|---|---|---|
| SCH-01 | Technical configuration delayed | Specialist capacity unavailable | Testing may start late | Confirm capacity and assess recovery options | IT Lead |
| SCH-02 | Testing identifies major defects | Solution not meeting requirements | Rework may delay implementation | Define test criteria and defect triage | Test Lead |
| SCH-03 | Training materials are late | Final process design changes | Training may be delayed | Prepare controlled drafts and confirm sign-off points | Training Lead |

### D. Weekly schedule update

**Reporting period:**  
**Prepared by:**  
**Baseline completion date:**  
**Current forecast completion date:**  
**Overall schedule status:**  

- Activities completed this period:
- Activities planned next period:
- Milestones achieved:
- Milestones at risk or missed:
- Critical path changes:
- Float consumed:
- Key dependencies:
- Schedule risks and issues:
- Recovery options:
- Decisions or escalations required:

## 15. Practical assessment

Use the Northstar activity network from Section 7.

1. What is the difference between a WBS and an activity schedule?
2. What is the predecessor of activity E?
3. Which activities are on the critical path?
4. What is the total project duration in working days?
5. How much total float does activity D have?
6. If activity D takes one additional working day, does the project finish later? Explain.
7. What is the difference between crashing and fast tracking?
8. Northstar's technical work is forecast to finish later than planned. What should the Project Coordinator do before recommending a revised completion date?

### Suggested answer guide

1. A WBS organises project scope into deliverables and work packages; the schedule sequences activities, estimates durations and assigns timing.
2. Activities C and D are both predecessors of E.
3. A, B, C, E, F, G and H.
4. 15 working days.
5. One working day.
6. In this simplified network, D's one day of float is consumed. E can still start at Day 9, so the overall finish remains Day 15. A further delay would affect the project finish unless other schedule logic changes.
7. Crashing adds resources or cost to shorten work; fast tracking overlaps activities that were previously sequential.
8. Validate the forecast and dependency, assess downstream impacts, obtain workstream input, review feasible options, update the forecast, document risks and escalate through the agreed governance route. The Coordinator should not unilaterally change the approved baseline.

## 16. Key takeaways

- A WBS breaks down scope; a schedule sequences and times the work.
- Dependencies establish the logical relationships between activities.
- A Gantt chart communicates timing; a network diagram helps analyse logic.
- The critical path determines the earliest possible completion date under the model's assumptions.
- Float indicates schedule flexibility, not necessarily unused resources.
- Milestones mark significant events and approvals.
- The schedule baseline is the approved reference point for monitoring.
- Crashing and fast tracking can shorten schedules but introduce cost, quality and delivery risks.
- Project Coordinators maintain accurate schedule information, validate updates, highlight variances and escalate issues.
- Material changes to approved dates or baselines must follow governance and change-control procedures.

**Portfolio note:** This document is a learning and demonstration artefact based on a fictional scenario. The activity durations, calculations and examples are illustrative and must not be presented as actual project achievements.
