# Power BI Project Performance Dashboard

## Case study

**Project:** Appointment Booking and Client Follow-Up Improvement  
**Organisation:** Northstar Client Services (fictional)  
**Purpose:** Demonstrate project reporting, data preparation, KPI design and management dashboard development.

> **Important:** This is a self-directed portfolio exercise. The organisation, people, dates, task progress, risks and actions are fictional sample data. Do not present the figures as actual client or employer results.

## 1. Files to import

Import these four CSV files into Power BI Desktop using **Home → Get data → Text/CSV**:

- [Task data](data/powerbi-tasks.csv)
- [Milestone data](data/powerbi-milestones.csv)
- [Risk data](data/powerbi-risks.csv)
- [Action data](data/powerbi-actions.csv)

In Power Query, set date columns to Date, probability/impact/score to Whole Number, and task progress to Decimal Number. Confirm that Progress is represented from 0 to 1 (format as Percentage in the model).

Rename the queries/tables exactly: Tasks, Milestones, Risks, Actions.

## 2. Recommended data model

For this compact project-control report, keep four separate fact-like tables and use the TaskID, MilestoneID, RiskID and ActionID as unique identifiers. There is no need to create artificial relationships between these separate registers. If you add shared Date or Workstream dimensions later, create one-to-many relationships from dimensions to the relevant tables.

## 3. DAX measures

Create the following measures. Table and column names must match the import names above.

```DAX
Total Tasks =
COUNTROWS(Tasks)

Completed Tasks =
CALCULATE(
    COUNTROWS(Tasks),
    Tasks[Status] = "Complete"
)

Task Completion % =
DIVIDE([Completed Tasks], [Total Tasks], 0)

Average Task Progress % =
AVERAGE(Tasks[Progress])

Open Risks =
CALCULATE(
    COUNTROWS(Risks),
    Risks[Status] = "Open"
)

High Risks (Score 15+) =
CALCULATE(
    COUNTROWS(Risks),
    Risks[Score] >= 15,
    Risks[Status] <> "Closed"
)

Overdue Actions =
CALCULATE(
    COUNTROWS(Actions),
    Actions[Status] <> "Complete",
    Actions[DueDate] < TODAY()
)

Total Milestones =
COUNTROWS(Milestones)

Completed Milestones =
CALCULATE(
    COUNTROWS(Milestones),
    Milestones[Status] = "Complete"
)
```

Format Task Completion % and Average Task Progress % as Percentage. Use whole-number formatting for counts.

## 4. Dashboard layout

### Top row — KPI cards
- Total Tasks
- Completed Tasks
- Task Completion %
- Open Risks
- Overdue Actions

### Middle row — delivery performance
- Clustered bar chart: task count by Workstream, with Status as legend.
- Bar chart: average Progress by Workstream.
- Donut chart: task count by Status.

### Bottom row — project controls
- Table: milestone, target date, owner, status.
- Table: open risks, score, owner and mitigation.
- Table: overdue or open actions, owner and due date.

### Slicers
Add slicers for Workstream, Status and Owner Role. Ensure that slicers affect only the visuals they should control.

## 5. Suggested visual formatting

Use a clean, professional layout:
- Page size: 16:9.
- Page title: Project Performance Dashboard.
- Subtitle: Northstar Client Services | Illustrative portfolio case study.
- Use consistent status colours and clear labels.
- Avoid 3D charts and unnecessary decorative visuals.
- Add a footer: Sample data — fictional training project.

## 6. Quality assurance checks

Before publishing:
1. Confirm all four CSV files load without errors.
2. Check date and numeric data types.
3. Confirm task IDs and other record IDs are unique.
4. Verify Total Tasks returns 17 and Completed Tasks returns 3 with the supplied sample data.
5. Verify Open Risks returns 4 and High Risks (Score 15+) returns 2.
6. Check filters and cross-highlighting.
7. Confirm overdue action counts respond to the current date and action status.
8. Label all sample data as illustrative.

## 7. Portfolio evidence to capture

Save screenshots of:
- The full dashboard page.
- Task status and workstream analysis.
- Risk and milestone reporting.
- A slicer interaction demonstrating filtering.

If you do not have Power BI Desktop access yet, keep this guide and datasets as the dashboard build specification; do not claim a finished Power BI dashboard until you have built and tested the report.

## 8. CV wording — only after building the report

"Developed a Power BI project performance dashboard using sample project-control data, presenting task completion, workstream progress, milestone status, risk exposure and overdue actions through interactive management reporting."

Only use this CV statement after you have personally built and tested the Power BI report.
