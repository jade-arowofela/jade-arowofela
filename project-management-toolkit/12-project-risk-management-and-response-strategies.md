# Project Risk Management and Risk Response Framework

## Project: Appointment Booking and Client Follow-Up Improvement

**Organisation:** Northstar Client Services (Fictional)  
**Project Coordinator:** Omojadesola Arowofela  
**Project Sponsor:** Head of Operations  
**Version:** 1.0  
**Status:** Illustrative framework — draft for review

> **Portfolio note:** Northstar Client Services, its people, risks, ratings, events and project details are fictional and illustrative. Scores and thresholds are training examples, not measured probabilities or actual project findings.

## 1. Purpose

This framework explains how project risks and opportunities are identified, assessed, prioritised, assigned, treated and monitored.

Risk management helps the project team anticipate uncertainty and take proportionate action before threats become issues. It also helps identify opportunities that could improve delivery or business outcomes.

A risk register should be maintained throughout the project and reviewed at agreed governance points.

## 2. Risk, issue, assumption and dependency

| Term | Meaning | Project example |
|---|---|---|
| Risk | An uncertain event or condition that could affect objectives | IT may not complete the test environment by the planned readiness date |
| Issue | A situation that has already occurred and requires action | The IT readiness date has been missed |
| Assumption | Something treated as true for planning, pending validation | Required user representatives will be available for UAT |
| Dependency | A relationship where one activity or outcome relies on another | Integrated testing depends on the test environment being ready |
| Opportunity | An uncertain event that could create a positive effect | An additional analyst may become available to accelerate independent test preparation |

A risk can become an issue when it occurs. Record and manage the issue, while retaining the risk history where useful for audit and learning.

## 3. Risk management lifecycle

1. **Identify:** Gather risks and opportunities from workshops, workstream updates, schedule reviews, assumptions and lessons learned.
2. **Describe:** Write each risk clearly, including its cause, uncertain event and potential effect.
3. **Assess:** Estimate probability and impact using the agreed scoring method.
4. **Prioritise:** Calculate exposure and determine the level of management attention required.
5. **Plan response:** Select a suitable strategy, actions, owner and trigger.
6. **Implement:** Complete agreed response actions and record evidence.
7. **Monitor:** Review changes in exposure, triggers, actions and residual risk.
8. **Close:** Close or transfer risks when they are no longer relevant, recording the reason.

## 4. Risk description and scoring

A useful risk statement follows this structure:

**Because of [cause], [uncertain event] may occur, resulting in [effect on project objectives].**

Example:

Because IT resource capacity and technical prerequisites have not yet been fully confirmed, the test environment may not be ready by the end of Week 5, resulting in a reduced testing window and potential delay to Week 6 acceptance.

### Probability scale

| Score | Rating | Illustrative guidance |
|---:|---|---|
| 1 | Rare | Very unlikely during the project |
| 2 | Unlikely | Could occur, but not expected |
| 3 | Possible | Reasonable possibility of occurrence |
| 4 | Likely | More likely than not, based on available evidence |
| 5 | Almost certain | Expected to occur unless conditions change |

### Impact scale

| Score | Rating | Illustrative guidance |
|---:|---|---|
| 1 | Insignificant | Minimal disruption; no meaningful effect on objectives |
| 2 | Minor | Manageable within the workstream |
| 3 | Moderate | Requires corrective action or management attention |
| 4 | Major | Material threat to a milestone, deliverable, cost or quality |
| 5 | Severe | Could prevent a key objective, acceptance or delivery commitment |

Use the organisation's approved scales and definitions where they exist. Ratings should be supported by evidence and consistent with project tolerances.

### Risk score

`Risk score = Probability × Impact`

Illustrative thresholds:

| Score | Rating | Suggested treatment |
|---:|---|---|
| 1–4 | Low | Manage through routine workstream controls |
| 5–9 | Moderate | Assign an owner and monitor response actions |
| 10–16 | High | Active mitigation and regular management review |
| 17–25 | Critical | Prompt escalation and management attention |

These thresholds are illustrative. A project governance framework may define different bands, escalation thresholds or mandatory responses. A low numerical score does not override a mandatory escalation for safety, security, legal, privacy or compliance concerns.

## 5. Risk Register

The following entries are illustrative training examples. Probability and impact scores are initial planning judgements, not statistical forecasts.

| Risk ID | Risk statement | Category | Probability | Impact | Score | Rating | Owner |
|---|---|---|---:|---:|---:|---|---|
| R01 | IT technical setup may not be completed by the end of Week 5, reducing time for testing and threatening Week 6 delivery | Technical / Schedule | 4 | 5 | 20 | Critical | IT Support Lead |
| R02 | Operational users may not be sufficiently involved in requirements and design, causing rework or poor adoption | Stakeholder / Scope | 3 | 4 | 12 | High | Operations Lead |
| R03 | Incomplete or inconsistent baseline data may make it difficult to demonstrate benefits | Data / Benefits | 3 | 4 | 12 | High | Reporting Lead |
| R04 | Limited user availability may delay UAT and acceptance | Resource / Schedule | 3 | 4 | 12 | High | Operations Lead |
| R05 | Unclear requirements may lead to deliverables that do not meet operational needs | Requirements / Quality | 3 | 4 | 12 | High | Operations Analyst |
| R06 | Users may not adopt the new tracker and follow-up process consistently | Change / Operational | 3 | 3 | 9 | Moderate | Operations Lead |
| R07 | Unauthorised changes may increase scope and affect the delivery deadline | Governance / Scope | 3 | 4 | 12 | High | Project Manager |
| R08 | Defects discovered late may leave insufficient time for correction and retesting | Quality / Schedule | 3 | 5 | 15 | High | Test Lead / Operations Lead |
| R09 | Unclear ownership of the dashboard after handover may affect ongoing reporting | Operational / Handover | 2 | 3 | 6 | Moderate | Reporting Lead |
| O01 | An additional technical resource may become available, allowing independent preparation or technical work to progress sooner | Opportunity / Resource | 2 | 3 | 6 | Moderate opportunity | IT Support Lead |

## 6. Risk response strategies

### Responses to threats

| Strategy | Meaning | Example |
|---|---|---|
| Avoid | Change the plan to eliminate the threat or protect the objective | Remove an unapproved feature from the current phase through authorised scope control |
| Mitigate | Reduce the probability or impact | Confirm IT prerequisites early and monitor technical readiness |
| Transfer | Allocate responsibility or financial consequences to a third party through an appropriate arrangement | Use a supplier contract with defined service obligations, where suitable |
| Accept | Acknowledge the risk and take no proactive action beyond monitoring, or prepare a contingency | Accept a low-impact risk with a named owner and review trigger |
| Escalate | Refer a risk beyond the team's authority to the appropriate management level | Escalate a forecast milestone failure to the sponsor |

Escalation is a governance route and can be used alongside another response strategy. It is not a substitute for assessing and managing the underlying risk.

### Responses to opportunities

| Strategy | Meaning | Example |
|---|---|---|
| Exploit | Take action to make the opportunity happen | Assign an available specialist to a critical independent work package |
| Enhance | Increase the probability or positive impact | Prepare work so an available resource can contribute immediately |
| Share | Partner with another party best placed to realise the opportunity | Work with a specialist supplier under an agreed arrangement |
| Accept | Take advantage if it occurs without committing additional effort | Use an available resource if capacity is confirmed |

## 7. Risk response action plan

| Risk ID | Response strategy | Mitigation / contingency actions | Trigger / early warning | Owner | Review point |
|---|---|---|---|---|---|
| R01 | Mitigate and escalate if triggered | Confirm technical tasks, resource capacity, prerequisites and forecast; prepare test materials independently; present recovery options if the readiness date is threatened | IT forecast slips, key prerequisite remains unresolved or readiness evidence is unavailable | IT Support Lead | At each technical checkpoint |
| R02 | Mitigate | Consult representative users, document requirements and obtain design feedback and approval | User feedback is missing or design objections emerge late | Operations Lead | Requirements and design reviews |
| R03 | Mitigate | Establish a consistent baseline, validate source records and document data limitations | Baseline cannot be reconciled or source records are incomplete | Reporting Lead | Before benefit measurement |
| R04 | Mitigate | Book UAT participants in advance and identify suitable alternates | Participants decline or availability is unconfirmed | Operations Lead | Before Week 6 |
| R05 | Mitigate | Use requirements traceability and obtain approval of acceptance criteria before development | Requirements remain ambiguous or are disputed | Operations Analyst | Requirements and design checkpoints |
| R06 | Mitigate | Provide practical training, user guidance and a feedback route; monitor adoption | Low training completion or repeated workarounds | Operations Lead | During rollout and post-handover |
| R07 | Avoid / mitigate | Use formal change control, communicate scope boundaries and record approvals | Work begins without an approved change reference | Project Manager | Weekly governance review |
| R08 | Mitigate | Prepare test cases early, conduct reviews, prioritise defects and protect retesting time | Critical test failures or defect backlog exceeds agreed tolerance | Test Lead / Operations Lead | During testing |
| R09 | Mitigate | Agree a named dashboard owner, support process and reporting responsibilities before closure | No receiving owner or support arrangement is confirmed | Reporting Lead | Handover review |
| O01 | Exploit / enhance if feasible | Confirm availability and skills; identify suitable independent work; agree allocation with the authorised resource owner | Resource availability is confirmed | IT Support Lead | Resource review |

## 8. Inherent, residual and target risk

- **Inherent risk:** Exposure before response actions are applied.
- **Residual risk:** Exposure remaining after planned or implemented responses.
- **Target risk:** The level of exposure the team expects to achieve after further actions, if successful.

Do not reduce a risk score merely because an action has been planned. Update the residual rating only when there is evidence that controls or response actions have changed the exposure.

### Example risk assessment

| Measure | Probability | Impact | Score | Explanation |
|---|---:|---:|---:|---|
| Inherent risk | 4 | 5 | 20 | Initial assessment before mitigation |
| Residual risk | To be reassessed | To be reassessed | Pending | Update after mitigation is implemented and evidenced |
| Target risk | 2 | 4 | 8 | Illustrative intended exposure if actions are effective |

The target score is not a guaranteed outcome.

## 9. Risk monitoring and escalation

The Project Coordinator should:

1. Review the risk register at agreed project meetings.
2. Ask owners for evidence-based updates.
3. Check triggers and early warning indicators.
4. Confirm that mitigation actions have owners and due dates.
5. Reassess probability and impact when circumstances change.
6. Escalate risks that exceed agreed tolerance or authority.
7. Record risks that have materialised as issues and manage them through the issue process.
8. Report significant exposure and response progress in the weekly status report.

### Escalation triggers

Escalate promptly when:

- A critical milestone is forecast to be missed.
- A high or critical risk exceeds the team's agreed tolerance.
- The response requires resources or approval outside the workstream owner's authority.
- A risk has materialised and is affecting delivery.
- Quality, security, privacy, legal or compliance concerns arise.
- A decision is needed before the next scheduled governance meeting to prevent avoidable impact.

## 10. Risk review meeting agenda

A focused risk review should cover:

1. New risks and opportunities.
2. Changes to probability, impact and exposure.
3. Status of mitigation actions.
4. New triggers or early warning signs.
5. Risks that have materialised into issues.
6. Risks requiring escalation or sponsor decisions.
7. Risks proposed for closure.
8. Owners and due dates for follow-up actions.

## 11. Reusable Risk Register Template

| Risk ID | Cause / uncertain event / effect | Category | Probability | Impact | Score | Rating | Response strategy | Mitigation / contingency | Trigger | Owner | Review date | Residual score | Status |
|---|---|---|---:|---:|---:|---|---|---|---|---|---|---|---|

## 12. Reusable Issue Log Template

| Issue ID | Date raised | Description | Impact | Priority / severity | Immediate action | Owner | Target resolution date | Status | Escalation / decision |
|---|---|---|---|---|---|---|---|---|---|

An issue is an event or condition that has already occurred. Track it through the issue log and link it to the original risk where appropriate.

## 13. Risk management responsibilities

| Project Coordinator | Risk Owner | Project Sponsor |
|---|---|---|
| Maintains the register and coordinates reviews | Owns a specific risk and its response | Sets risk appetite and tolerances with governance |
| Follows up on mitigation actions | Implements agreed actions | Resolves escalations within sponsor authority |
| Reports exposure and changes | Monitors triggers and residual risk | Approves significant responses or trade-offs |
| Facilitates escalation | Provides evidence-based updates | Ensures appropriate governance attention |

The risk owner is accountable for managing the assigned risk. The Project Coordinator supports visibility, coordination and reporting.

## 14. Key learning points

- A risk is uncertain; an issue has already occurred.
- Good risk statements identify cause, event and effect.
- Probability and impact help prioritise management attention.
- Risk scores are decision-support tools, not precise predictions.
- Response strategies should be appropriate to the risk and project context.
- Every material risk should have an owner, actions and review trigger.
- Residual exposure should only be reassessed using evidence.
- Risk management is continuous throughout the project lifecycle.

**Document status:** Illustrative framework — draft for review.
