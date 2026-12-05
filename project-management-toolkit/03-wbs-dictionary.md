# WBS Dictionary

## Project: Appointment Booking and Client Follow-Up Improvement

**Organisation:** Northstar Client Services (Fictional)  
**Project Coordinator:** Omojadesola Arowofela  
**Project Sponsor:** Head of Operations  
**Version:** 1.0  
**Status:** Draft for review and approval

> **Portfolio note:** Northstar Client Services, its personnel roles, processes, and project details are fictional and illustrative. No confidential employer or client information is included.

## 1. Purpose

This WBS Dictionary expands the work packages in the project's Work Breakdown Structure (WBS). It defines the work, expected outputs, accountable roles, dependencies, and completion criteria needed to plan and control delivery.

The role titles below are proposed project roles, not named individuals. The Project Coordinator coordinates and monitors delivery; workstream owners remain accountable for their assigned outputs. The sponsor or designated governance authority approves scope, key deliverables, and changes.

## 2. Role key

| Role | Main responsibility |
|---|---|
| Project Sponsor (PS) | Provides direction, approves the charter, major decisions, scope changes and final acceptance |
| Project Coordinator (PC) | Coordinates planning, actions, reporting, meetings, dependencies, risks and documentation |
| Operations Lead (OL) | Owns operational process requirements and operational acceptance |
| Operations Analyst (OA) | Reviews processes, gathers requirements and designs operational tools |
| IT Support Lead (IT) | Advises on technical requirements, environment readiness and technical support |
| Reporting Analyst (RA) | Designs and validates reporting logic and dashboard outputs |
| Training Lead (TL) | Develops training materials and coordinates user training |
| User Representatives (UR) | Provide user input, participate in testing and confirm usability |

## 3. Work package dictionary

### 1.0 Project Initiation

| WBS ID | Work package and description | Accountable role | Key output | Completion / acceptance criteria | Predecessor |
|---|---|---|---|---|---|
| 1.1 | Confirm project objectives — clarify the problem, intended benefits and measurable outcomes | PS | Agreed objectives | Sponsor confirms objectives and success measures are documented | — |
| 1.2 | Identify project stakeholders — identify people or groups affected by or able to influence delivery | PC | Stakeholder list | Relevant sponsor, users and delivery functions are identified with roles | 1.1 |
| 1.3 | Confirm scope and exclusions — define included deliverables, boundaries and out-of-scope work | PS | Scope statement | Sponsor confirms scope, exclusions and assumptions | 1.1 |
| 1.4 | Develop project charter — consolidate purpose, objectives, scope, governance, risks and high-level milestones | PC | Draft project charter | Charter is complete and submitted for approval | 1.1–1.3 |
| 1.5 | Obtain charter approval — secure formal authorisation to proceed | PS | Approved charter | Sponsor approval is recorded | 1.4 |
| 1.6 | Conduct project kick-off — communicate objectives, roles, ways of working and immediate actions | PC | Kick-off record and action log | Meeting completed; decisions, owners and actions recorded | 1.5 |

### 2.0 Requirements and Process Analysis

| WBS ID | Work package and description | Accountable role | Key output | Completion / acceptance criteria | Predecessor |
|---|---|---|---|---|---|
| 2.1 | Review appointment booking process — map current booking steps, hand-offs and controls | OA | Current-state process map | Process steps and pain points reviewed with Operations Lead | 1.6 |
| 2.2 | Review client follow-up process — examine how follow-up actions are recorded, assigned and closed | OA | Current-state follow-up map | Existing process and gaps documented and reviewed | 1.6 |
| 2.3 | Identify operational challenges — analyse bottlenecks, errors, delays and information gaps | OL | Problem and opportunity log | Issues are documented with evidence or stakeholder validation | 2.1, 2.2 |
| 2.4 | Consult stakeholders and users — gather needs and practical feedback from affected users | PC | Consultation notes | Relevant user groups consulted and feedback recorded | 1.2, 2.1, 2.2 |
| 2.5 | Document requirements — translate validated needs into clear functional and operational requirements | OA | Requirements specification | Requirements are clear, prioritised and traceable to project objectives | 2.3, 2.4 |
| 2.6 | Validate and approve requirements — review requirements with sponsor and relevant owners | OL | Approved requirements baseline | Required stakeholders confirm requirements; decisions are recorded | 2.5 |

### 3.0 Solution Design

| WBS ID | Work package and description | Accountable role | Key output | Completion / acceptance criteria | Predecessor |
|---|---|---|---|---|---|
| 3.1 | Define appointment tracker requirements — specify fields, statuses, controls and reporting needs | OA | Tracker specification | Fields and workflow requirements map to approved requirements | 2.6 |
| 3.2 | Design appointment tracker — create the tracker structure and user workflow | OA | Tracker design | Operations Lead and user representatives review the design | 3.1 |
| 3.3 | Define follow-up register requirements — specify action, owner, due date and status fields | OA | Follow-up register specification | Required tracking fields and workflow are documented | 2.6 |
| 3.4 | Design follow-up register — create the register structure and usage workflow | OA | Register design | Operations Lead and user representatives review the design | 3.3 |
| 3.5 | Define dashboard requirements — identify KPIs, data sources, filters and reporting frequency | RA | Dashboard requirements | KPI definitions and reporting needs are agreed | 2.6 |
| 3.6 | Design dashboard — prepare layout, visuals and calculation logic | RA | Dashboard design | KPI definitions, layout and calculation approach are reviewed | 3.5 |
| 3.7 | Draft SOP — document the proposed booking and follow-up procedures | OL | Draft SOP | Procedures cover key steps, responsibilities and exception handling | 2.6 |
| 3.8 | Review and approve solution designs — coordinate formal review of tracker, register, dashboard and SOP designs | OL | Approved design pack | Relevant owners approve designs before development begins | 3.2, 3.4, 3.6, 3.7 |

### 4.0 Deliverable Development

| WBS ID | Work package and description | Accountable role | Key output | Completion / acceptance criteria | Predecessor |
|---|---|---|---|---|---|
| 4.1 | Build appointment tracker — create the tracker using the approved design | OA | Working appointment tracker | Tracker structure matches approved design | 3.8 |
| 4.2 | Configure appointment status fields — configure agreed statuses, validation and instructions | OA | Configured status fields | Status options and validation behave as specified | 4.1 |
| 4.3 | Build client follow-up register — create the register using the approved design | OA | Working follow-up register | Register structure matches approved design | 3.8 |
| 4.4 | Configure follow-up tracking fields — configure owners, due dates, action statuses and required fields | OA | Configured follow-up fields | Required fields and status controls work as specified | 4.3 |
| 4.5 | Develop reporting dashboard — build dashboard using approved KPI definitions and authorised test data | RA | Working dashboard | Dashboard displays agreed measures using approved data sources | 3.8 |
| 4.6 | Configure performance indicators — implement and check KPI calculations and definitions | RA | Configured KPI measures | Calculations reconcile to agreed definitions and test cases | 4.5 |
| 4.7 | Complete appointment management SOP — finalise procedures to reflect the approved process and tools | OL | Completed SOP | SOP is consistent with approved workflow and ready for review | 3.7, 4.1, 4.3 |
| 4.8 | Conduct internal deliverable review — check completeness and consistency before formal testing | PC | Internal review record | Review findings are recorded; critical issues are resolved or logged | 4.2, 4.4, 4.6, 4.7 |

### 5.0 Testing and Quality Assurance

| WBS ID | Work package and description | Accountable role | Key output | Completion / acceptance criteria | Predecessor |
|---|---|---|---|---|---|
| 5.1 | Prepare test scenarios and cases — define expected results for key workflows and KPIs | OA | Test plan and test cases | Test cases cover agreed requirements and acceptance criteria | 2.6, 3.8 |
| 5.2 | Confirm technical environment readiness — verify access, permissions and any technical prerequisites | IT | Environment readiness confirmation | Required environment and access are available and documented | 3.8 |
| 5.3 | Test appointment tracker — execute functional tests for booking fields, statuses and workflows | OA | Tracker test results | Test cases pass or defects are logged with owners and actions | 4.2, 5.1, 5.2 |
| 5.4 | Test follow-up register — test assignment, due dates, statuses and record updates | OA | Register test results | Test cases pass or defects are logged with owners and actions | 4.4, 5.1, 5.2 |
| 5.5 | Validate dashboard — check data integrity, KPI calculations, filters and displayed results | RA | Dashboard validation results | Outputs reconcile to approved test data and KPI definitions | 4.6, 5.1, 5.2 |
| 5.6 | Record and resolve defects — prioritise defects, assign owners, retest fixes and document outcomes | Relevant workstream owner | Defect log and retest evidence | Critical defects are resolved; remaining accepted issues are documented | 5.3, 5.4, 5.5 |
| 5.7 | Conduct user acceptance testing — ask representative users to test agreed end-to-end scenarios | OL | UAT results | Users complete scenarios and record acceptance or issues | 5.6 |
| 5.8 | Obtain deliverable acceptance — secure documented approval of deliverables against acceptance criteria | PS | Acceptance record | Sponsor or delegated approver records acceptance and any conditions | 5.7 |

### 6.0 Implementation and Training

| WBS ID | Work package and description | Accountable role | Key output | Completion / acceptance criteria | Predecessor |
|---|---|---|---|---|---|
| 6.1 | Prepare implementation plan — define rollout steps, timing, responsibilities and support arrangements | PC | Implementation plan | Plan is reviewed by Operations Lead and sponsor | 5.8 |
| 6.2 | Prepare training materials — develop user guides and practical training exercises | TL | Training pack | Materials reflect accepted tools and approved SOP | 5.8 |
| 6.3 | Deliver user training — provide instruction and demonstrate the new workflows | TL | Training attendance and feedback | Intended users receive training; attendance and feedback are recorded | 6.2 |
| 6.4 | Deploy approved project tools — make accepted tools available for operational use | IT | Deployment confirmation | Tools are accessible to authorised users and deployment is recorded | 6.1, 5.8 |
| 6.5 | Communicate new procedures — explain process changes, responsibilities and support routes | OL | User communication | Affected users receive clear instructions and know where to get support | 6.1, 6.2 |
| 6.6 | Provide initial implementation support — monitor early use and coordinate issue resolution | OL | Support and issue log | Initial issues are logged, assigned and resolved or handed over | 6.3, 6.4, 6.5 |

### 7.0 Project Closure and Review

| WBS ID | Work package and description | Accountable role | Key output | Completion / acceptance criteria | Predecessor |
|---|---|---|---|---|---|
| 7.1 | Review project objectives and outcomes — compare actual delivery with approved objectives | PC | Outcomes review | Each objective is assessed with supporting evidence | 6.6 |
| 7.2 | Measure performance against targets — assess agreed KPIs using available baseline and post-implementation data | RA | KPI performance report | Results, measurement period and data limitations are documented | 7.1 |
| 7.3 | Obtain stakeholder feedback — gather feedback on usability, process and implementation | PC | Stakeholder feedback summary | Feedback is collected and key themes documented | 6.6 |
| 7.4 | Document lessons learned — capture what worked, what did not and recommendations | PC | Lessons learned log | Lessons have clear descriptions and actionable recommendations | 7.1, 7.3 |
| 7.5 | Complete project handover — transfer ownership, documentation and ongoing support responsibilities | OL | Handover pack | Receiving owner confirms receipt and ongoing responsibilities | 7.2, 7.4 |
| 7.6 | Obtain sponsor sign-off — present closure evidence and request formal project closure approval | PS | Closure approval | Sponsor records approval or outstanding conditions | 7.5 |
| 7.7 | Archive project documentation — organise final approved project records | PC | Archived project file | Required project records are complete and stored in the agreed location | 7.6 |

## 4. Work package control standards

Each work package should be managed using the following minimum controls:

1. **Unique identifier:** Use the WBS code to trace work across the schedule, action log, RAID log and status reports.
2. **Single accountable owner:** Assign one role accountable for the work package, even when several people contribute.
3. **Defined output:** State the tangible deliverable or evidence expected.
4. **Measurable acceptance criteria:** Define how the project team will determine that the work is complete.
5. **Dependencies:** Confirm predecessor work and any external constraints before committing to dates.
6. **Status and change control:** Track progress and record approved changes through the project governance process.

## 5. Governance and assumptions

- Role assignments are proposed and must be confirmed during project planning.
- Dependencies shown are logical planning relationships, not a dated schedule or a complete critical-path analysis.
- The project schedule will define activity-level sequencing, duration, dates, resource allocation and milestones.
- Acceptance criteria should be agreed with the relevant owner before work begins.
- Testing and quality assurance must not be removed merely to recover schedule delay. Any scope, schedule or acceptance change must follow the agreed change-control process.
- Performance targets should be measured against an agreed baseline and defined measurement period.

## 6. Next planning step

Use the WBS and this dictionary to create the project activity list and schedule. The schedule should identify activities, durations, owners, dependencies, milestones, resource requirements and the critical path.

**Document status:** Draft for review and approval.
