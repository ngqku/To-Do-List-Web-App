# Task Breakdown

**Team:**\
Ngaku: Admin (repo, deploy, decisions, debugging), General tasks\
Mutyaba: General tasks\
Khamisi: General tasks\
**Final deadline:** Sunday 3 January 2027

## Table 1: Task Breakdown

| ID | Task | Assigned to | Deadline | Done |
|---|---|---|---|---|
| **Core** | | | | |
| T1 | Set up GitHub repository | Ngaku | Wed 30 Dec | <input type="checkbox" checked> |
| T2 | Choose stack and hosting | Ngaku | Wed 30 Dec | <input type="checkbox" checked> |
| T3 | Design database | Ngaku | Wed 30 Dec | <input type="checkbox" > |
| T4 | Create app skeleton | Ngaku | Wed 31 Dec | <input type="checkbox" > |
| T5 | Deploy skeleton | Ngaku | Thu 31 Dec | <input type="checkbox" > |
| T6 | Build sign-up, login, logout | Mutyaba | Thu 31 Dec | <input type="checkbox" > |
| T7 | Add sessions and page protection | Mutyaba | Thu 31 Dec | <input type="checkbox" > |
| T8 | Build sign-up and login pages | Mutyaba | Thu 31 Dec | <input type="checkbox" > |
| T9 | Build list API | Khamisi | Thu 31 Dec | <input type="checkbox" > |
| T10 | Build item API | Khamisi | Fri 1 Jan | <input type="checkbox" > |
| T11 | Build list screens | Khamisi | Fri 1 Jan | <input type="checkbox" > |
| T12 | Build item screens | Mutyaba | Fri 1 Jan | <input type="checkbox" > |
| T13 | Style done items and show open count | Khamisi | Fri 1 Jan | <input type="checkbox" > |
| T14 | Make layout responsive | Khamisi | Sat 2 Jan | <input type="checkbox" > |
| T15 | Test security | Mutyaba | Sat 2 Jan | <input type="checkbox" > |
| T16 | Test and debug the live app | Ngaku | Sat 2 Jan | <input type="checkbox" > |
| T17 | Write README | Ngaku | Sun 3 Jan | <input type="checkbox" > |
| T18 | Create test account | Ngaku | Sun 3 Jan | <input type="checkbox" > |
| T19 | Submit deliverables | Ngaku | Sun 3 Jan | <input type="checkbox" > |
| **Stretch goals (optional)** | | | | |
| S1 | Dark mode | Ngaku | Sun 3 Jan | <input type="checkbox" > |
| S2 | Filters and "clear completed" | Khamisi | Sun 3 Jan | <input type="checkbox" > |
| S3 | Accessibility | Mutyaba | Sun 3 Jan | <input type="checkbox" > |
| S4 | Due dates and overdue highlight | Khamisi | Sun 3 Jan | <input type="checkbox" > |
| S5 | Drag-and-drop reorder | Khamisi | Sun 3 Jan | <input type="checkbox" > |
| S6 | Automated tests on every push (CI) | Ngaku | Sun 3 Jan | <input type="checkbox" > |
| S7 | Password reset or Google/GitHub sign-in | Mutyaba | Sun 3 Jan | <input type="checkbox" > |
| S8 | Share a list | Mutyaba | Sun 3 Jan | <input type="checkbox" > |
| S9 | Demo video (max 3 minutes) | Ngaku | Sun 3 Jan | <input type="checkbox" > |

## Table 2: Task Details, Requirements and Dependencies

| ID | What is expected | Depends on |
|---|---|---|
| **Core** | | |
| T1 | Repo with `.gitignore` and `.env.example`, teammates added, no secrets committed | None |
| T2 | Team agrees on language, framework, database, login method and host | None |
| T3 | Users, lists and items, each list linked to its owner | T2 |
| T4 | App runs locally and connects to the database | T1, T2 |
| T5 | Public HTTPS URL, with secrets stored in the host's settings | T4 |
| T6 | Email or username with password, stored hashed (never plain text) | T3, T4 |
| T7 | Login survives refresh; signed-out visitors are sent to login | T6 |
| T8 | Clear errors for wrong credentials, duplicate accounts and empty fields | T6 |
| T9 | Create, view, rename and delete lists; users reach only their own | T3, T7 |
| T10 | Add, edit, mark done/not done and delete items; users reach only their own | T9 |
| T11 | Create, view, rename and delete lists, with delete confirmation | T9 |
| T12 | Add, edit, tick, untick and delete items | T10, T11 |
| T13 | Done items struck through; each list shows its open count | T12 |
| T14 | Usable on phone and desktop without instructions | T8, T11, T12, T13 |
| T15 | Try another user's data via URL and API; check password hashing, secrets and HTTPS | T5, T7, T10 |
| T16 | Every required feature works on the live URL, including from a second device; Ngaku leads debugging | T5, T14, T15 |
| T17 | What was built, stack, hosting, local setup, known issues | T16 |
| T18 | Email and password, at least one list, mix of done and open items | T16 |
| T19 | Live URL, repo link (shared with judges if private), README, test account | T17, T18 |
| **Stretch goals (optional)** | | |
| S1 | Light/dark switch, readable in both | T16 |
| S2 | Show All, Open or Done; button removes completed items | T16 |
| S3 | Full keyboard use and screen-reader labels | T16 |
| S4 | Set a date on an item; overdue items stand out | T16 |
| S5 | New item order is saved after refresh | T16 |
| S6 | Tests for login and data access run automatically | T16 |
| S7 | Choose one of the two and make it work on the live URL | T16 |
| S8 | Owner shares a list with another user; others still have no access | T16 |
| S9 | Walkthrough of the live app | T16 |

## Team rules
- Start stretch goals only after T16 passes, and never at the expense of the core app.
- Finish stretch work by 23:59 on 3 January. Make sure everything is working by then
- Make sure you are not late on your deadline by more than 24hrs
- @ngqku is assigned the lighter tasks to balance their responsibilities managing the repo, deployments, integration testing, and debugging.
- **If stack behind seek for help in the group chat**