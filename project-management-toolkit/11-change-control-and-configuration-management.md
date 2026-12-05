# Change Control and Configuration Management Framework

## Project: Appointment Booking and Client Follow-Up Improvement

**Organisation:** Northstar Client Services (Fictional)  
**Project Coordinator:** Omojadesola Arowofela  
**Project Sponsor:** Head of Operations  
**Version:** 1.0  
**Status:** Illustrative framework — draft for review and approval

> **Portfolio note:** Northstar Client Services, its stakeholders, requests, decisions and project details are fictional and illustrative. This document is a training example and does not describe actual employer or client activity.

## 1. Purpose

This framework explains how proposed changes to project scope, requirements, schedule, cost, quality, resources and deliverables are identified, assessed, approved, implemented and recorded.

It also explains configuration management: the process of identifying, controlling, tracking and maintaining approved versions of project deliverables and documents.

Change control and configuration management work together:

- **Change control** determines whether a proposed change should be authorised.
- **Configuration management** ensures approved project products and documents are correctly identified, versioned, stored and traceable.

## 2. Why change control matters

Without a controlled process, projects can experience:

- Scope creep caused by unapproved additions.
- Missed milestones due to unassessed work.
- Budget overruns and unplanned resource demands.
- Conflicting versions of requirements or deliverables.
- Incomplete testing and unclear acceptance criteria.
- Disagreements about who authorised a change.

A request is not an approved change simply because it was discussed in a meeting or sent in an email. It must follow the project's agreed approval process.

## 3. Change control roles and responsibilities

| Role | Responsibility |
|---|---|
| Requestor | Describes the requested change, reason, expected benefit and urgency |
| Project Coordinator | Logs the request, coordinates impact assessment, tracks its status, records decisions and communicates outcomes |
| Project Manager | Reviews the request, coordinates analysis and recommends a course of action within delegated authority |
| Workstream Leads / Subject Matter Experts | Assess technical, operational, schedule, resource, cost and quality implications |
| Project Sponsor | Approves or rejects changes reserved to sponsor authority and resolves escalated trade-offs |
| Change Control Board (CCB), if established | Reviews and decides changes within its formally delegated authority |
| Configuration Manager / Document Owner | Maintains controlled versions, configuration records and access to approved artefacts |
| Deliverable Owner | Implements approved changes and provides evidence of verification and acceptance |

**Governance principle:** The Project Coordinator facilitates the process and maintains records. They should not approve changes unless that authority has explicitly been delegated to them.

## 4. Change control workflow

1. **Submit:** The requestor describes the proposed change and its business justification.
2. **Log:** The Project Coordinator assigns a unique ID and records the request in the Change Request Log.
3. **Screen:** Confirm that the request is sufficiently clear, within project governance and not a duplicate.
4. **Assess:** Obtain impact analysis from relevant owners.
5. **Recommend:** Present options, trade-offs and a recommendation to the authorised decision-maker.
6. **Decide:** Record approval, rejection, deferral or withdrawal, including rationale and conditions.
7. **Plan:** For approved changes, identify implementation tasks, owners, dates, dependencies, costs and test requirements.
8. **Update:** Update affected baselines and controlled documents after formal authorisation.
9. **Implement:** Deliver the change under the approved plan.
10. **Verify and close:** Confirm that the change meets its acceptance criteria, update records and close the request.

## 5. Change Request Log

The following is an illustrative example. The request is shown as proposed, not approved.

| Change ID | Date raised | Requestor | Description | Reason / expected benefit | Priority | Status | Decision authority |
|---|---|---|---|---|---|---|---|
| CR-001 | Illustrative Week 4 | Operations Lead | Add automated SMS appointment reminders to the tracker | Potentially reduce missed appointments and improve client communication | Medium | Proposed — impact assessment required | Project Sponsor / authorised change authority |

### Reusable Change Request Log

| Change ID | Date raised | Requestor | Change description | Justification | Priority | Owner for assessment | Status | Decision reference |
|---|---|---|---|---|---|---|---|---|

## 6. Change impact assessment

Each request should be assessed against all relevant project constraints and controls.

| Assessment area | Questions to consider | Assessment owner |
|---|---|---|
| Scope | Does the request add, remove or alter an agreed deliverable or requirement? | Project Manager / Business Analyst |
| Schedule | What activities, dependencies and milestones will be affected? Is the critical path affected? | Project Manager / Planner |
| Cost | Are additional licences, suppliers, resources or expenses required? | Project Manager / Finance |
| Resources | Are the required skills and people available? What other work would be displaced? | Workstream Leads |
| Quality | Are acceptance criteria, testing effort or quality standards affected? | Quality / Test Lead |
| Risk | Does the change create new risks or alter existing risks and assumptions? | Project Manager / Risk Owner |
| Technical | Is the change technically feasible, secure, supportable and compatible with the solution? | IT Lead |
| Operations | Does it alter workflows, responsibilities, training or ongoing support? | Operations Lead |
| Benefits | Does it improve, reduce or delay expected business benefits? | Benefits Owner |
| Compliance / data | Are privacy, security, regulatory or records-management reviews required? | Relevant authorised specialist |

### Impact assessment outcome

The assessment should state:

- Estimated effect on scope and deliverables.
- Schedule impact, including dependencies, critical path and available float.
- Cost and resource implications.
- Quality, testing and acceptance implications.
- New or changed risks.
- Impact on benefits and operational readiness.
- Feasible options and recommendation.
- Any assumptions or information still required.

Do not present estimates as confirmed facts. Identify the person responsible for validating each estimate.

## 7. Worked example: proposed SMS reminder feature

**Request:** Add automated SMS appointment reminders to the appointment tracker.

**Business rationale:** The Operations team believes reminders may reduce missed appointments.

**Initial assessment questions:**

| Area | Questions / possible implications |
|---|---|
| Scope | Is SMS functionality included in the approved requirements? If not, this is a scope change |
| Schedule | Does the feature require new development, integration, testing or supplier onboarding? |
| Cost | Are messaging charges, platform fees or additional licences required? |
| Technical | Is a messaging service available and approved? Are integration and support requirements understood? |
| Data protection | What personal data would be processed, by whom and under what approved controls? |
| Quality | What test cases are needed for message content, delivery, failures and incorrect contact details? |
| Operations | Who maintains contact details, handles opt-outs and responds to delivery failures? |
| Benefits | How will any reduction in missed appointments be measured and attributed? |

**Recommendation:** Do not commit to implementation until technical feasibility, cost, privacy, operational ownership and schedule impacts have been assessed. Present the sponsor with options such as approving the feature for a later phase, approving it within the current project if feasible, or rejecting/defering it.

**Decision:** No decision is assumed in this example. The authorised decision-maker must record the outcome.

## 8. Change decision record

| Field | Example entry |
|---|---|
| Change ID | CR-001 |
| Decision reference | To be assigned |
| Decision status | Proposed — pending assessment |
| Decision authority | Project Sponsor / authorised change authority |
| Options | Approve for current phase; defer to future phase; reject |
| Recommendation | Complete impact assessment before deciding |
| Decision rationale | To be completed by decision-maker |
| Conditions | To be completed if approved |
| Date | To be completed |
| Related actions | To be assigned after decision |

### Decision outcomes

- **Approved:** The change is authorised subject to any recorded conditions.
- **Approved with conditions:** The change may proceed only when stated conditions are met.
- **Rejected:** The change will not be implemented; rationale is recorded.
- **Deferred:** No implementation authority is granted yet; a review date or trigger is recorded.
- **Withdrawn:** The requestor has withdrawn the request.

A deferred request is not an approval. A proposed change must not be implemented before authorisation, except where a documented emergency procedure explicitly permits it.

## 9. Baseline management

A baseline is a formally approved reference used to measure and control project performance.

If a change is approved and affects a baseline:

1. Record the approval and effective date.
2. Update the affected scope, schedule, cost or requirements baseline as authorised.
3. Retain the previous baseline and its version history.
4. Record the reason for the change and link it to the change request.
5. Communicate the revised baseline to affected stakeholders.
6. Ensure reports use the correct approved baseline.

**Important distinction:** Updating a working schedule to show a forecast is not the same as changing the approved schedule baseline. A baseline change requires the appropriate governance approval.

## 10. Configuration management

Configuration management ensures that project products and documents can be identified, controlled, retrieved and traced throughout their lifecycle.

For this project, controlled configuration items may include:

- Project Charter.
- Approved requirements and acceptance criteria.
- Work Breakdown Structure and WBS Dictionary.
- Approved project schedule and milestone baseline.
- Appointment tracker and follow-up register.
- Dashboard definitions and reporting outputs.
- SOP and user guidance.
- Test plans, test evidence and acceptance records.
- RAID Log, Action Log and Decision Log.
- Approved change requests and closure records.

### Configuration item register

| Configuration ID | Item | Owner | Current version | Status | Storage / reference |
|---|---|---|---|---|---|
| CI-001 | Project Charter | Project Coordinator | v1.0 | Draft / approval to confirm | Approved project repository |
| CI-002 | Requirements baseline | Operations Lead | v1.0 | Approval to confirm | Approved project repository |
| CI-003 | Project schedule | Project Manager / Coordinator | v1.0 | Baseline status to confirm | Approved project repository |
| CI-004 | Appointment tracker | Operations Analyst | v0.1 | In development | Controlled project workspace |
| CI-005 | Follow-up register | Operations Analyst | v0.1 | In development | Controlled project workspace |
| CI-006 | Reporting dashboard | Reporting Analyst | v0.1 | In development | Controlled project workspace |
| CI-007 | SOP and user guidance | Operations Lead / Training Lead | v0.1 | Draft | Controlled project workspace |
| CI-008 | Test plan and evidence | Test Lead | v0.1 | Draft | Controlled project workspace |

The versions and statuses above are illustrative examples. The live register should reflect actual controlled artefacts.

## 11. Document version control

A simple version-control convention can help distinguish drafts from approved documents.

| Version | Typical use |
|---|---|
| v0.1, v0.2 | Early drafts and working revisions |
| v0.9 | Review copy nearing approval |
| v1.0 | First formally approved issue |
| v1.1, v1.2 | Minor approved updates |
| v2.0 | Major approved revision |

The organisation's document-control policy takes precedence if it defines a different convention.

Each controlled document should identify:

- Document title and unique reference.
- Owner and approver.
- Version number.
- Status, such as draft, under review or approved.
- Issue date and review date.
- Change summary.
- Storage location and access permissions.

Do not overwrite or circulate obsolete versions as if they were current. Retain superseded versions in accordance with the organisation's records policy.

## 12. Change and configuration control checks

Before a change is implemented, confirm:

- [ ] A unique change reference exists.
- [ ] The request and business justification are clear.
- [ ] Relevant impact assessments are complete.
- [ ] Risks and dependencies have been reviewed.
- [ ] The authorised decision-maker has recorded a decision.
- [ ] Conditions of approval have been satisfied.
- [ ] Implementation tasks and owners are agreed.
- [ ] Testing and acceptance criteria are defined.
- [ ] Affected baselines and configuration items are identified.
- [ ] Stakeholders have been informed.
- [ ] Updated versions and decision evidence are stored.

## 13. Escalation principles

Escalate a change request when:

- It affects an approved project baseline.
- It creates material cost, schedule or resource implications.
- It changes an agreed business requirement or acceptance criterion.
- It introduces significant technical, security, privacy or operational risk.
- It conflicts with another stakeholder's requirements.
- The request cannot be assessed within the Project Coordinator's authority.
- A decision delay threatens a milestone or delivery commitment.

The Project Coordinator should provide a clear summary of the request, impact, options, recommendation and date by which a decision is needed.

## 14. Reusable Change Request Form

**Change ID:**  
**Date submitted:**  
**Requestor:**  
**Change title:**  
**Description of requested change:**  
**Business justification / expected benefit:**  
**Urgency / priority:**  
**Affected deliverables:**  
**Impact on scope:**  
**Impact on schedule:**  
**Impact on cost / resources:**  
**Impact on quality / testing:**  
**Impact on risks / dependencies:**  
**Impact on operations / support:**  
**Recommendation:**  
**Decision authority:**  
**Decision:**  
**Decision date:**  
**Conditions / follow-up actions:**  
**Related baseline and document updates:**  
**Verification / closure evidence:**  

## 15. Key learning points

- A request is not an approved change.
- Impact assessment should cover scope, schedule, cost, resources, quality, risk, operations and benefits.
- Approval must come from the authorised decision-maker.
- Approved baseline changes must be recorded and communicated.
- Configuration management controls versions and traceability of project artefacts.
- The Project Coordinator maintains records, coordinates analysis and follows up implementation.
- Quality and acceptance controls should not be bypassed to accommodate an unassessed change.

**Document status:** Illustrative framework — draft for review and approval.
