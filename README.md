# HAJIRA — EWU Attendance Management System

A normalized (3NF) relational database and Oracle APEX web application built for **CSE302: Database Systems** at East West University (EWU).

## Key Features
- **11-Table 3NF Relational Schema:** `DEPARTMENT`, `STUDENT`, `FACULTY`, `COURSE`, `SECTION`, `ENROLLMENT`, `CLASS_SESSION`, `ATTENDANCE`, `ATTENDANCE_AUDIT`, `LEAVE_REQUEST`, and `APP_USERS`.
- **Automated PL/SQL Triggers:**
  - `TRG_ATTENDANCE_AUDIT`: Logs every status change (`old_status`, `new_status`, `changed_by`, `change_date`).
  - `TRG_LEAVE_APPROVAL_SYNC`: Automatically updates `ABSENT` records to `EXCUSED` when a leave request is approved.
- **Bulk Attendance Interactive Grid:** Session-filtered classroom roll-call entry in a single atomic transaction.
- **Role-Based Access Control (RBAC):** Custom authentication and authorization schemes for `ADMIN`, `FACULTY`, and `STUDENT` roles.
- **Executive Analytics Dashboard:** Live KPI cards and Oracle JET charts tracking attendance distribution and departmental attendance rates.

## Repository Contents
- `hajira_schema_and_triggers.sql` — Complete Oracle DDL, constraints, indexes, triggers, and sample dataset.
- `f11895.sql` — Exported Oracle APEX application (Workspace: `GROUP_9_PROJECT`).
