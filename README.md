# ENGAGE. — AIUB English Club Volunteer Portal

**One place to coordinate volunteers, recognize their work, and preserve the story of every semester.**

[**Explore the live portal**](https://arafat-rahman.alwaysdata.net/dashboard) · [**GitHub repository**](https://github.com/arafat-rahman-lisan/AIUB_English_Club_Volunteers_Portal)

## Why I built it

As a **Logistics & Event Management Executive at AIUB English Club**, I help coordinate volunteers across teams, events, and semesters. The challenge was keeping applications, team assignments, event participation, attendance, and contribution recognition organized without losing each volunteer's history.

**ENGAGE.** brings those workflows together: a public-facing volunteer community and a controlled workspace for the people managing it.

> **The goal:** make volunteer management more accountable, semester-aware, and human — not just another list of names.

## Volunteer experience

| **01 · Discover the community** | **02 · Explore members & rankings** |
|:---:|:---:|
| ![Volunteer dashboard](screenshots/01-dashboard.png) | ![Volunteer cards and points](screenshots/02-volunteer-cards.png) |
| Search, team filters, semester selection | Member cards, activity, contribution points |

| **03 · Personal event showcase** | **04 · Event gallery** |
|:---:|:---:|
| ![Volunteer profile carousel](screenshots/03-profile-showcase.png) | ![Event listings](screenshots/04-events.png) |
| Synchronized semester, photo & event sliders | Event details and participation |

| **05 · Contribution history** |
|:---:|
| ![Contribution history](screenshots/05-contributions.png) |
| Standard and bonus awards, including revoked entries |

## Admin workspace

| **01 · Operational overview** | **02 · Volunteer management** |
|:---:|:---:|
| ![Admin overview](screenshots/06-admin-overview.png) | ![Volunteer manager](screenshots/07-admin-volunteers.png) |
| Applications, volunteers, events and points | Review accounts, edit details, assign teams, suspend or remove |

| **03 · Points & recognition** | **04 · Event operations** |
|:---:|:---:|
| ![Points administration](screenshots/08-admin-points.png) | ![Event administration](screenshots/09-admin-events.png) |
| Award, categorize and revoke contributions | Create, edit and archive semester events |

| **05 · Attendance tracking** |
|:---:|
| ![Attendance administration](screenshots/10-admin-attendance.png) |
| Record event attendance and hours contributed |

## How it works

- **Applications → approval:** Google sign-in creates a pending volunteer application; admins review, approve or reject it and manage the assigned team.
- **Semester-based roster:** one volunteer account can have different memberships across semesters, preserving earlier participation.
- **Event-to-profile storytelling:** a volunteer's event photos, captions, semester and event title move together in a synchronized carousel.
- **Recognizing real contributions:** standard/bonus point awards carry a reason and history. Revocations remain visible in the ledger.
- **Accountable operations:** administrators manage attendance, contribution hours, event records, volunteers, executive comments and activity history.

## Stack & design decisions

| Layer | Implementation |
|---|---|
| Backend | **PHP 8.2+**, object-oriented MVC-style structure |
| Database | **SQLite**, accessed through PDO and prepared queries |
| Frontend | **HTML, CSS, vanilla JavaScript**; server-rendered PHP views |
| Authentication | **Google OAuth 2.0**, authorization-code flow, state + PKCE; admin password fallback |
| Media | Uploaded images validated and converted to **WebP**; files stored outside the web root |
| Visual system | **Burgundy, blush & warm white**, translucent glass panels, **Manrope** typography, serif accents |
| Motion | Responsive carousels, subtle text effects and progressive **Three.js** ambient decoration |
| Hosting | **alwaysdata**, with only `public/` exposed as the web root |

**Engineering details:** role-based authorization, CSRF protection, password hashing, server-side input validation, audit records, and semester-aware point calculations.

## What this solved

**Before:** volunteer coordination and recognition required tracking multiple moving parts across events and changing semesters.  
**With ENGAGE.:** there is one workflow for recruitment, assignments, attendance, events, contribution points, and each volunteer's personal record.

Built from a real club operations need, with both the **team-management perspective** and the **volunteer experience** in mind.

---

**Project / implementation:** Arafat Rahman Lisan  
**Role:** Logistics & Event Management Executive, AIUB English Club

*This repository is a project showcase. Live user records, private configuration, sessions, and the production database are intentionally not published here.*
