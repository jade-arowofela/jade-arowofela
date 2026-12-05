# 15. Project Quality Management and Quality Assurance

> **Portfolio scenario:** Northstar Client Services is a fictional organisation improving appointment booking and client follow-up. All requirements, examples, thresholds and test results in this document are illustrative and are not evidence of a real project outcome.

## 1. Learning objectives

By the end of this lesson, you should be able to:

- Explain quality planning, quality assurance and quality control.
- Translate stakeholder needs into measurable quality requirements.
- Define acceptance criteria for project deliverables.
- Coordinate reviews, testing and inspections.
- Maintain a defect and non-conformance log.
- Understand corrective action, preventive action and rework.
- Support deliverable approval and sign-off.
- Report quality performance and escalate unresolved defects.

## 2. What is project quality management?

Project quality management is the set of activities used to establish quality requirements, ensure processes are suitable, and verify that project deliverables meet agreed standards.

Three important concepts:

| Concept | Meaning | Example |
|---|---|---|
| Quality planning | Decide what quality means and how it will be measured | Define tracker acceptance criteria |
| Quality assurance (QA) | Provide confidence that appropriate processes are being followed | Review whether the agreed testing process is applied |
| Quality control (QC) | Inspect outputs and identify defects | Test the tracker and record errors |

**Remember:** QA focuses on confidence in the process; QC focuses on checking the deliverable. They work together and are not interchangeable.

## 3. Define quality requirements

A deliverable should have clear, measurable requirements before work begins.

Weak requirement: "Create a good appointment tracker."

Stronger requirement: "The appointment tracker must record client reference, appointment date, appointment status and assigned staff member, and must flag incomplete mandatory fields."

A quality requirement should be:

- Clear and unambiguous.
- Measurable or objectively verifiable.
- Relevant to user and business needs.
- Agreed by the appropriate stakeholder.
- Traceable to a project requirement.
- Testable using an agreed method.

Do not invent quality standards after delivery simply to make an output pass. Agree requirements and acceptance criteria with the appropriate owner before testing.

## 4. Create a quality management plan

A quality management plan explains how quality will be planned, assessed, controlled and approved during the project.

It should identify:

- Applicable policies, standards and procedures.
- Quality requirements for each deliverable.
- Review and testing methods.
- Roles and responsibilities.
- Acceptance criteria and authorised approvers.
- Defect recording and resolution processes.
- Evidence and document-retention requirements.
- Reporting frequency and escalation thresholds.

### Illustrative Northstar quality plan

| Deliverable | Quality requirement | Verification method | Acceptance authority |
|---|---|---|---|
| Appointment tracker | Mandatory fields and status options work as specified | Functional test and user review | Operations Lead |
| Follow-up register | Due dates and completion status are recorded accurately | Sample-record test | Operations Lead |
| Standard operating procedure | Steps are clear, complete and approved | Document review | Process Owner |
| Power BI dashboard | Agreed measures reconcile to validated source data | Data validation and reconciliation | Data / Business Owner |
| Training materials | Content reflects approved process and is understandable | Review and pilot session | Operations Lead |

These are illustrative examples. In a live project, confirm who has formal acceptance authority and which organisational standards apply.

## 5. Write acceptance criteria

Acceptance criteria are the conditions that must be met for a deliverable to be accepted.

Good criteria should be specific and objectively verifiable.

### Example: appointment tracker

| ID | Acceptance criterion | Evidence |
|---|---|---|
| AC-01 | Each record contains a unique client reference | Test records |
| AC-02 | Appointment date is a valid date | Boundary and invalid-input tests |
| AC-03 | Appointment status uses the approved status list | Functional test |
| AC-04 | Mandatory fields cannot be left blank | Validation test |
| AC-05 | An authorised user can update a record | User access test |
| AC-06 | Summary counts reconcile to the underlying test records | Reconciliation check |

Avoid vague criteria such as "easy to use" unless you define how usability will be assessed, for example through an agreed user test and feedback threshold.

## 6. Understand verification and validation

These terms are related but distinct.

- **Verification:** Does the deliverable meet its specified requirements? "Did we build it correctly?"
- **Validation:** Does the deliverable meet the user's actual need? "Did we build the right thing?"

Example:

- Verification: Confirm the tracker correctly calculates the number of appointments.
- Validation: Ask operational users to test whether the tracker supports their real booking and follow-up workflow.

A deliverable can pass technical tests but still fail to meet operational needs. Both perspectives matter.

## 7. Plan testing and inspection

Testing should be proportionate to the deliverable's risk and complexity.

Common testing types include:

| Test type | Purpose | Example |
|---|---|---|
| Functional testing | Check that features work | Save and update an appointment |
| Data validation | Check accuracy and completeness | Confirm dates and references are valid |
| Integration testing | Check connected components work together | Confirm an approved data transfer works |
| User acceptance testing (UAT) | Confirm users can perform required tasks | Operations staff complete booking scenarios |
| Regression testing | Check changes have not broken existing functions | Re-test previously passed functions after a fix |
| Usability testing | Assess ease of use | Observe users completing common tasks |
| Document review | Check clarity and completeness | Review SOP against approved process |

### Basic test case structure

A test case should record:

1. Test ID and related requirement.
2. Purpose and scenario.
3. Preconditions and test data.
4. Steps to execute.
5. Expected result.
6. Actual result.
7. Pass / fail status.
8. Tester, date and evidence reference.
9. Defect reference if the test fails.

### Illustrative test cases

| Test ID | Scenario | Expected result |
|---|---|---|
| TC-001 | Enter a valid appointment record | Record saves successfully |
| TC-002 | Leave mandatory client reference blank | System flags the missing field |
| TC-003 | Enter an invalid date | Validation prevents or flags the entry |
| TC-004 | Update appointment status | Updated status is displayed correctly |
| TC-005 | Compare dashboard total with test records | Totals reconcile |

Use synthetic data for portfolio demonstrations. Never include confidential client or employer records.

## 8. Record and manage defects

A defect is a flaw or failure in a deliverable that causes it not to meet a requirement or expected behaviour.

A defect log provides traceability from discovery through resolution and retesting.

### Illustrative defect log

| Defect ID | Description | Severity | Owner | Status | Retest result |
|---|---|---|---|---|---|
| DEF-001 | Mandatory field validation does not trigger | High | IT Analyst | Open | Not tested |
| DEF-002 | Dashboard total differs from test data | Medium | Data Analyst | In progress | Pending |
| DEF-003 | SOP contains outdated process wording | Low | Project Coordinator / Process Owner | Resolved | Passed |

Severity describes the impact of the defect. Priority describes how urgently it should be addressed. A high-severity defect will often be high priority, but the two terms are not identical.

### Typical defect lifecycle

1. Identify and record the defect.
2. Assess severity, priority and impact.
3. Assign an owner.
4. Investigate and agree corrective action.
5. Implement the fix.
6. Retest against the original acceptance criteria.
7. Perform regression testing where appropriate.
8. Record evidence and close only when authorised criteria are met.

A defect should not be marked resolved merely because someone says it has been fixed. Retesting and evidence are important.

## 9. Corrective action, preventive action and rework

| Term | Meaning | Example |
|---|---|---|
| Corrective action | Address the cause of an existing problem | Fix a faulty validation rule |
| Preventive action | Reduce the likelihood of a potential problem | Add a peer review before future releases |
| Rework | Correct a deliverable that does not meet requirements | Rewrite an inaccurate SOP section |

Where appropriate, investigate root causes rather than repeatedly correcting symptoms.

A simple root-cause technique is the **Five Whys**:

- Problem: Dashboard totals are incorrect.
- Why? Some records are excluded.
- Why? The filter does not include a newly approved status.
- Why? The status list changed without the dashboard logic being reviewed.
- Why? The change-control hand-off did not include a data impact check.
- Why? The process did not define that review responsibility.

Potential improvement: Add a mandatory data impact review to the change process and retest affected dashboard measures.

This is an illustrative investigation, not a finding about a real organisation.

## 10. Quality metrics and reporting

Quality metrics help assess whether deliverables meet agreed standards.

| Measure | Calculation / method | What it shows |
|---|---|---|
| Test pass rate | Passed tests ÷ executed tests × 100 | Test execution results |
| Defect count | Number of recorded defects | Volume of identified defects |
| Defect closure rate | Closed defects ÷ total defects × 100 | Progress resolving defects |
| Reopen rate | Reopened defects ÷ closed defects × 100 | Possible weakness in fixes |
| Acceptance rate | Accepted deliverables ÷ deliverables submitted × 100 | Formal acceptance progress |
| Rework effort | Hours spent correcting defects | Cost of poor quality |

Example:

- 40 tests executed.
- 36 passed.
- Test pass rate = 36 ÷ 40 × 100 = **90%**.

A 90% pass rate does not automatically mean the deliverable should be accepted. The four failed tests may relate to critical requirements. Always assess defect severity and the agreed acceptance criteria.

## 11. Quality gates and deliverable sign-off

A quality gate is a formal checkpoint where evidence is reviewed before work proceeds to the next stage.

An illustrative tracker quality gate might require:

- All mandatory acceptance criteria tested.
- Critical defects resolved.
- High-priority defects resolved or formally accepted through authorised governance.
- User acceptance completed.
- Supporting documentation updated.
- Test evidence retained.
- Acceptance decision recorded by the authorised owner.

### Sign-off record

| Field | Example |
|---|---|
| Deliverable | Appointment tracker |
| Version | 1.0 |
| Acceptance criteria | AC-01 to AC-06 |
| Test evidence | Test log and user review |
| Outstanding defects | List or none |
| Decision | Accepted / rejected / conditionally accepted |
| Approver | Authorised Operations Lead |
| Date | [Enter date] |
| Conditions | [Record any agreed conditions] |

Conditional acceptance should only be used where the organisation's governance permits it, with conditions, owners and deadlines documented. Do not treat silence or informal positive feedback as formal acceptance.

## 12. Roles and responsibilities

**Project Sponsor**
- Ensures quality expectations align with project objectives.
- Supports resolution of significant quality issues.
- Approves decisions within their authority.

**Project Manager**
- Owns the overall quality management approach.
- Ensures appropriate resources and controls are in place.
- Coordinates resolution of significant quality issues.

**Project Coordinator**
- Maintains quality plans, test schedules and defect logs.
- Coordinates reviews, testing sessions and sign-off meetings.
- Tracks defects, owners, deadlines and evidence.
- Reports quality exceptions and overdue actions.
- Ensures project records are stored appropriately.

**Quality / Technical Specialist**
- Defines or applies relevant technical standards.
- Conducts reviews and tests within their remit.
- Provides evidence and recommendations.

**Business / Process Owner**
- Confirms operational requirements.
- Participates in user acceptance.
- Accepts deliverables where formally authorised.

The Project Coordinator supports and tracks quality activities but should not independently approve specialist technical compliance or business acceptance without delegated authority.

## 13. Reusable templates

### A. Quality requirements register

| ID | Deliverable | Requirement | Measurement / evidence | Approver | Status |
|---|---|---|---|---|---|
| QR-01 | [Enter] | [Enter] | [Enter] | [Enter] | Draft |

### B. Test log

| Test ID | Requirement ID | Test scenario | Expected result | Actual result | Pass / fail | Evidence |
|---|---|---|---|---|---|---|
| TC-001 | QR-01 | [Enter] | [Enter] | [Enter] | [Enter] | [Enter] |

### C. Defect log

| Defect ID | Description | Severity | Priority | Owner | Due date | Status | Retest |
|---|---|---|---|---|---|---|---|
| DEF-001 | [Enter] | [Enter] | [Enter] | [Enter] | [Enter] | Open | Pending |

### D. Deliverable review checklist

- [ ] Deliverable matches approved scope and requirements.
- [ ] Acceptance criteria are documented.
- [ ] Appropriate review and testing completed.
- [ ] Test evidence is retained.
- [ ] Defects are recorded and assessed.
- [ ] Critical issues resolved or escalated.
- [ ] Documentation and version are correct.
- [ ] Authorised stakeholder has reviewed the output.
- [ ] Formal acceptance or rejection is recorded.
- [ ] Outstanding conditions have owners and due dates.

### E. Quality review meeting agenda

1. Confirm deliverables under review.
2. Review acceptance criteria.
3. Summarise testing completed and results.
4. Review open defects and severity.
5. Confirm corrective actions and owners.
6. Identify outstanding risks and dependencies.
7. Make or escalate acceptance recommendations.
8. Record decisions and next steps.

## 14. Practical assessment

Northstar's appointment tracker has been tested. Out of 50 test cases, 45 passed. Five failed:

- Two failures relate to mandatory field validation.
- Two failures relate to dashboard totals.
- One failure relates to formatting in the user guide.

The Operations Lead wants to begin user training immediately.

Answer these questions:

1. Calculate the test pass rate.
2. Why is the pass rate alone insufficient to decide whether the tracker is ready?
3. Which defects should be investigated first, and why?
4. What should the Project Coordinator record in the defect log?
5. What evidence should be available before user acceptance?
6. Who should formally accept the tracker?
7. What should happen if a defect is fixed but fails retesting?

### Suggested answer guide

1. 45 ÷ 50 × 100 = **90%**.
2. The failed tests may affect critical requirements. Acceptance depends on the nature of the failures and agreed criteria, not only the percentage passed.
3. Investigate mandatory field validation and dashboard reconciliation first because they may affect data completeness and reporting accuracy. Confirm actual severity through impact assessment.
4. Record defect ID, description, requirement affected, evidence, severity, priority, owner, due date, status and retest outcome.
5. Approved requirements, completed test cases, test evidence, resolved or authorised outstanding defects, user review and the formal acceptance record.
6. The authorised business or process owner, in this scenario potentially the Operations Lead, if delegated authority is confirmed.
7. Reopen or retain the defect as unresolved, record the failed retest, investigate further and agree another corrective action.

## 15. Key takeaways

- Quality must be planned, not inspected in only at the end.
- QA assesses whether suitable processes are being followed; QC checks deliverables.
- Acceptance criteria should be clear and measurable.
- Verification checks conformance to requirements; validation checks suitability for user needs.
- Defects need owners, priorities, evidence and retesting.
- A high test pass rate does not automatically mean a deliverable is acceptable.
- Formal sign-off must come from the authorised stakeholder.
- The Project Coordinator maintains quality records and coordinates follow-through.

**Portfolio note:** This document is a learning and demonstration artefact based on a fictional scenario. All figures and test results are illustrative and must not be presented as actual project achievements.
