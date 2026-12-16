# Campus Lost-and-Found Portal

A centralized web-based platform designed to help students and university staff report, discover, claim, and recover lost belongings within a campus environment.

## 1. Project Overview

Lost belongings on university campuses are often reported through informal channels, making it difficult for owners and finders to connect.

The Campus Lost-and-Found Portal proposes a centralized solution where users can report lost or found items, search existing reports, receive potential match suggestions, and track the recovery process.

The system also proposes an AI-assisted matching mechanism that analyses item descriptions, photographs, and structured attributes to identify potentially related reports.

**Important:** AI matching provides recommendations only. Final ownership verification and item handover are handled by a Security Officer.

## 2. Objectives

- Provide a centralized platform for lost-and-found reporting.
- Enable users to search and filter item reports.
- Support image and text-based matching.
- Allow owners to submit ownership claims.
- Enable Security Officers to verify claims and coordinate handovers.
- Provide notifications about potential matches and recovery updates.
- Maintain role-based access and administrative control.

## 3. System Actors

| Actor | Responsibilities |
|---|---|
| Owner | Reports lost items, searches for matches and submits claims. |
| Finder | Reports items found on campus. |
| Security Officer | Reviews claims, verifies ownership and records handovers. |
| Campus Administrator | Manages users, access permissions and report moderation. |
| Notification Service | Sends email/SMS updates. |

## 4. Key Features

- User authentication and role-based access.
- Lost-item and found-item reporting.
- Optional photograph uploads.
- Search and filtering by item attributes.
- AI-assisted image and text similarity matching.
- Ranked potential match recommendations.
- Ownership claim submission and review.
- Recovery status tracking.
- Email/SMS notifications.
- Administrative management.

## 5. System Workflow

The proposed workflow connects lost-item and found-item reports through a common matching process.

![Project Workflow](Images/Project_Workflow.png)

## 6. AI-Assisted Matching

The proposed matching mechanism combines:

- **Image similarity:** Compares visual representations of uploaded item photographs.
- **Semantic text similarity:** Identifies descriptions with similar meanings, even when different words are used.
- **Structured attributes:** Considers category, colour, location and date.

The system combines these signals to rank potentially related lost and found reports.

![AI Matching Workflow](Images/AI_Matching_Workflow.png)

AI-generated suggestions do not establish ownership. A Security Officer must verify the claim before the item is handed over.

## 7. Software Development Methodology

Six software development process models were evaluated using a project-specific weighted decision matrix:

1. Waterfall
2. Incremental
3. Prototyping
4. Spiral
5. Scrum
6. Extreme Programming (XP)

**Selected approach: Scrum-inspired Agile development with an initial prototyping phase.**

The weighted evaluation produced the following results:

| Rank | Methodology | Weighted Score |
|---|---|---:|
| 1 | Scrum | 4.48/5 |
| 2 | Prototyping | 3.59/5 |
| 3 | Incremental | 3.53/5 |
| 4 | XP | 3.50/5 |
| 5 | Spiral | 3.11/5 |
| 6 | Waterfall | 2.22/5 |

Scrum was selected because it supports evolving requirements, stakeholder feedback and early delivery of usable features.

As this is an individual academic project, the methodology is adapted into a lightweight personal development workflow rather than a full multi-person Scrum team.

## 8. Proposed Technology Stack

| Component | Proposed Technology |
|---|---|
| Frontend | Responsive web interface |
| Application Backend | Python Flask |
| AI Service | Python FastAPI |
| Database | MySQL |
| AI Matching | Image and text embeddings, cosine similarity and hybrid ranking |
| Notifications | External Email/SMS service |

These technologies represent the proposed architecture and are subject to implementation.

## 9. Project Planning and Estimation

The project planning includes:

- Work Breakdown Structure (WBS)
- Gantt Chart
- Network Diagram
- Project estimation and scheduling

### Work Breakdown Structure

![WBS Diagram](Images/WBS_Diagram.png)

### Gantt Chart

![Gantt Chart](Images/Gantt_Chart.png)

### Network Diagram

![Network Diagram](Images/Network_Diagram.png)

## 10. Project Documentation

- [Project Report (PDF)](Documents/Campus_Lost_and_Found_Project_Report.pdf)
- [Weighted Decision Matrix (Excel)](Project_Documentation/Campus_Lost_and_Found_Decision_Matrix.xlsx)
## 11. Project Scope Boundaries

The initial project scope includes authentication, reporting, search, AI-assisted matching, claims, verification, notifications and administration.

The initial version excludes facial recognition, automatic proof of ownership, police database integration, CCTV integration, payment functions and native mobile applications.

## 12. Project Status

This repository currently contains the project report, diagrams, planning documents and methodology evaluation.

The proposed system design and implementation plan are documented here. Features should be considered planned until they are implemented and tested.

---

**Course:** BCSE301L – Software Engineering  
**Project:** Campus Lost-and-Found Portal  
**Project Type:** Individual Academic Project
