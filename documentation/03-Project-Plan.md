
# Project Plan & Work Breakdown Structure

**Project:** BtCoins Admin  
**Prepared by:** Çinarə Mustafayeva  
**Role:** Project Manager & Business Analyst (Academic Case Study)  
**Version:** 1.0  
**Status:** Proposed Project Plan

---

## 1. Planning Overview

The BtCoins Admin project was structured to demonstrate IT project planning, work decomposition, resource allocation, scheduling, and progress monitoring within a FinTech business scenario.

The project was planned using IWorkAny, with responsibilities distributed across eight designated team positions.

## 2. Project Baseline

| Parameter | Details |
|---|---|
| Project Start | December 21, 2026 |
| Planned Completion | February 18, 2027 |
| Duration | 60 calendar days |
| Planned Team Size | 8 members |
| Main Work Packages | 10 |
| Revised Estimated Budget | 60,000 AZN |
| Workflow | Kanban |
| Planning Tool | IWorkAny |

## 3. Planning Approach

The project combines structured lifecycle planning with Kanban-based task visualization.

The planning process includes:

- Scope definition
- Work breakdown structure development
- Task prioritization
- Resource allocation
- Schedule estimation
- Dependency identification
- Milestone definition
- Progress monitoring
- Risk identification

## 4. Work Breakdown Structure (WBS)

| WBS ID | Work Package | Responsible Role |
|---|---|---|
| 1.0 | Project Scope and System Architecture | Project Manager |
| 2.0 | Server and Test Environment Preparation | Developer |
| 3.0 | Business and Software Requirements Analysis | Business Analyst |
| 4.0 | System Design | UI/UX Designer |
| 5.0 | Software Development | Developer |
| 6.0 | Testing and Quality Assurance | QA Specialist |
| 7.0 | User Training | Business Analyst |
| 8.0 | Documentation | Project Manager |
| 9.0 | Pilot Implementation | Product Review Representative |
| 10.0 | Deployment and Post-Implementation Evaluation | Project Manager |

The work packages were divided into smaller activities to improve accountability, scheduling, and monitoring.

### Task List

![Project Task List - Part 1](../screenshots/task-list-01.png)

![Project Task List - Part 2](../screenshots/task-list-02.png)

## 5. Detailed Work Package Example

### WBS 5.0 — Software Development

| WBS ID | Planned Activity |
|---|---|
| 5.1 | Admin Panel Interface Development |
| 5.2 | Customer Management Module |
| 5.3 | User and Role Management |
| 5.4 | KYC Module Development |
| 5.5 | Financial Transaction Management |
| 5.6 | Live Support Module |
| 5.7 | Reporting and Statistics |
| 5.8 | System Integration |
| 5.9 | Software Verification |

### Subtask Management

![Software Development Subtasks](../screenshots/subtasks.png)

Work decomposition supports:

- Clear responsibility allocation
- Improved task estimation
- Identification of dependencies
- Better progress visibility
- More structured quality control

## 6. Project Schedule

| Phase | Start Date | End Date | Duration |
|---|---|---|---:|
| Scope and Architecture | 21 Dec 2026 | 24 Dec 2026 | 4 days |
| Infrastructure Preparation | 25 Dec 2026 | 29 Dec 2026 | 5 days |
| Requirements Analysis | 30 Dec 2026 | 05 Jan 2027 | 7 days |
| System Design | 06 Jan 2027 | 11 Jan 2027 | 6 days |
| Software Development | 12 Jan 2027 | 01 Feb 2027 | 21 days |
| Testing | 02 Feb 2027 | 08 Feb 2027 | 7 days |
| Training | 09 Feb 2027 | 11 Feb 2027 | 3 days |
| Documentation | 12 Feb 2027 | 14 Feb 2027 | 3 days |
| Pilot Implementation | 15 Feb 2027 | 16 Feb 2027 | 2 days |
| Deployment and Evaluation | 17 Feb 2027 | 18 Feb 2027 | 2 days |
| **Total** | | | **60 days** |

## 7. Gantt Chart

The following Gantt chart represents the proposed project schedule.

```mermaid
gantt
    title BtCoins Admin - Project Timeline
    dateFormat YYYY-MM-DD
    axisFormat %d %b

    section Initiation
    Scope and Architecture :a1, 2026-12-21, 4d
    Infrastructure         :a2, after a1, 5d

    section Analysis and Design
    Requirements Analysis  :a3, after a2, 7d
    System Design          :a4, after a3, 6d

    section Implementation
    Software Development   :a5, after a4, 21d

    section Quality Assurance
    Testing                :a6, after a5, 7d

    section Preparation
    User Training          :a7, after a6, 3d
    Documentation          :a8, after a7, 3d

    section Release
    Pilot Implementation   :a9, after a8, 2d
    Deployment             :a10, after a9, 2d
```

## 8. Task Dependencies

The proposed baseline uses Finish-to-Start (FS) dependencies between the main work packages.

| Activity | Predecessor | Dependency |
|---|---|---|
| Infrastructure | Scope and Architecture | FS |
| Requirements Analysis | Infrastructure | FS |
| System Design | Requirements Analysis | FS |
| Software Development | System Design | FS |
| Testing | Software Development | FS |
| Training | Testing | FS |
| Documentation | Training | FS |
| Pilot Implementation | Documentation | FS |
| Deployment | Pilot Implementation | FS |

### Dependency Workflow

```mermaid
flowchart TD
    A[Scope and Architecture] --> B[Infrastructure]
    B --> C[Requirements Analysis]
    C --> D[System Design]
    D --> E[Software Development]
    E --> F[Testing]
    F --> G[Training]
    G --> H[Documentation]
    H --> I[Pilot Implementation]
    I --> J[Deployment and Evaluation]
```

## 9. Project Milestones

| ID | Milestone | Target Date |
|---|---|---|
| M-01 | Scope Definition Completed | 24 Dec 2026 |
| M-02 | Requirements Review | 05 Jan 2027 |
| M-03 | System Design Review | 11 Jan 2027 |
| M-04 | Development Completion | 01 Feb 2027 |
| M-05 | Quality Assurance Review | 08 Feb 2027 |
| M-06 | Pilot Evaluation | 16 Feb 2027 |
| M-07 | Final Project Acceptance | 18 Feb 2027 |

These milestones represent planned targets rather than achieved results.

## 10. Critical Path Considerations

Under the simplified sequential scheduling model, all ten main work packages form a single critical chain.

The estimated duration is 60 calendar days, with no planned schedule buffer between the main phases.

A delay in any activity could affect the proposed completion date unless corrective action or schedule adjustment is introduced.

A detailed critical path analysis would require further validation of resource availability, task dependencies, and activity durations.

## 11. Task Prioritization

| Priority | Description |
|---|---|
| High | Activities essential to system functionality, security or project delivery |
| Medium | Supporting activities required for organized project execution |
| Low | Optional improvements that may be deferred |

Priorities were assigned according to the importance of each planned activity.

## 12. Project Monitoring

Project monitoring was structured using the following mechanisms:

- Kanban workflow visualization
- Task and subtask tracking
- Responsibility allocation
- Planned deadlines
- Task priorities
- Project progress indicators
- Project reporting
- Milestone reviews

### Kanban Board

![Project Kanban Board](../screenshots/kanban-board.png)

## 13. Proposed Project Performance Indicators

| Indicator | Proposed Measurement |
|---|---|
| Task Completion Rate | Completed tasks / Total tasks x 100 |
| On-Time Completion Rate | Tasks completed on time / Completed tasks x 100 |
| Budget Utilization | Actual expenditure / Planned budget x 100 |
| Milestone Achievement | Achieved milestones / Planned milestones x 100 |
| Test Pass Rate | Passed test cases / Executed test cases x 100 |

These indicators are proposed monitoring metrics. No actual implementation performance is claimed.

## 14. Schedule Control

The proposed schedule control process includes:

- Regular review of task status
- Identification of overdue activities
- Assessment of schedule deviations
- Evaluation of dependency-related delays
- Review of resource availability
- Corrective action planning
- Documentation of approved schedule changes

---

## Document Note

This document was prepared as part of an academic IT project management portfolio.

The screenshots demonstrate project planning and task organization in IWorkAny. Personal identifiers have been redacted for privacy.

The schedule reflects the intended planning baseline. Some dates displayed in the original tool screenshots differ by one day and have not been reconciled.

The Gantt chart, dependency model, milestones, and performance indicators were developed as additional portfolio planning artifacts.

No actual software implementation, financial operations, or production deployment is claimed.

**Author:** Çinarə Mustafayeva
