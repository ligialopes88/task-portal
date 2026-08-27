   🇧🇷 [Leia em Português](README.pt-br.md)

   
# Task Portal

A task management and internal communication portal for small teams, built entirely **no-code** with [Bubble.io](https://bubble.io).

**Live app:** https://ligialopes88.bubbleapps.io/version-test

---

## 📋 About the project

Small teams at early-stage digital service companies often coordinate work through informal channels — WhatsApp messages, loose spreadsheets, scattered notes. This leads to lost context, duplicated effort, and no clear picture of who owns what or where a task actually stands.

**Task Portal** solves this by giving a team a single place to:

- Create **projects** and organize work by team
- Create **tasks** within each project, with title, description and due date
- Assign an **owner** and track the **creator** of each task
- Track **status** (To do / In progress / Done) and **priority** (Low / Medium / High) per task, updated in real time
- Discuss progress through **comments** attached to each task

This project was built for the *No-code & Low-code Fundamentals* course (UniFECAF), applying relational data modeling, workflow logic, responsive UI, and publishing — all inside Bubble.

---

## 🚀 How to access and test

1. Go to: **https://ligialopes88.bubbleapps.io/version-test**
2. Sign up with an email and password, or log in if you already have an account.
3. On the **Dashboard**, create a new project (name + description).
4. Click the project to open the **Project** page and create a new task.
5. Click the task to open the **Task** page:
   - Change the **status** and **priority** from the dropdowns (saves automatically).
   - Write a comment and submit it — it appears in the task's comment list.
6. Use the **"← Back"** buttons to navigate back (Task → Project → Dashboard).

No special access needed — anyone can sign up and test the full flow themselves.

---

## 🧩 Data model

| Entity | Key fields | Relationships |
|---|---|---|
| **Team** | name | — |
| **User** | team | Team |
| **Project** | name, description | Team |
| **Task** | title, description, due_date, status, priority | project (Project), assigned_to (User), created_by (User) |
| **Comment** | text | task (Task), author (User) |

`status` and `priority` are **Option Sets** (fixed value lists), keeping the data consistent. Every relationship is modeled as a direct reference to another Data Type — Bubble's equivalent of a foreign key in a relational database.

Full details on the data model, workflows, and evidence screenshots are in the project's theoretical document (`documento_teorico_portal_tarefas.docx`).

---

## ⚙️ Key workflows

| User action | What happens |
|---|---|
| Creates a project | A new Project record is created and the form clears automatically |
| Creates a task | A new Task record is created, linked to the current project, and the form clears |
| Changes status/priority | The Task record updates in real time — no "save" button needed |
| Writes a comment | A new Comment record is created, linked to the task and the author, and the field clears |
| Clicks "← Back" | Navigates to the previous page, carrying the right data (e.g. the current task's project) |

---

## 🖥️ Screens and navigation

| Screen | What it shows | Usability notes |
|---|---|---|
| **Index** (login/sign up) | Login and account creation form | Primary action (log in) is prominent; new users sign up on the same screen, no extra navigation needed |
| **Dashboard** | New-project form + list of the user's projects | Form always visible at the top, list below — matching the natural "create → see it created" flow |
| **Project** | Project details + new-task form + task list | "← Back" button returns straight to the Dashboard; project name stays visible at the top so users always know where they are |
| **Task** | Task details, status/priority dropdowns, comment list | "← Back" returns to the correct project (not a generic list); status and priority save on selection, with no extra confirmation step |

Every screen follows the same visual pattern (white cards with soft shadows over a light-gray background, buttons and inputs sharing the same global style), keeping the experience consistent across the whole app.

---

## 🛠️ Tech stack

- **[Bubble.io](https://bubble.io)** — no-code platform for the database, business logic (workflows), and UI, all in one visual environment.
- **Bubble Data Types & Option Sets** — relational data modeling.
- **Bubble Workflows** — business logic (record creation, real-time updates, page navigation).
- **Bubble Deploy** — app publishing (Free plan).

---

## 📸 Screenshots

**Index — Login / Sign up**

![Login](screenshots/01-index-login.png)

**Dashboard — Create project & project list**

![Create project](screenshots/02-dashboard-new-project.png)
![My projects](screenshots/03-dashboard-my-projects.png)

**Project — Project details & tasks**

![Project](screenshots/04-project-view.png)
![Task list](screenshots/05-project-tasks-list.png)

**Task — Details, status/priority & comments**

![Task detail](screenshots/06-task-detail.png)
![Comments](screenshots/07-task-comments.png)

---

## 🔗 Links

- **Live app:** https://ligialopes88.bubbleapps.io/version-test
- **Theoretical document + functionality evidence (database and workflows):** `documento_teorico_portal_tarefas.docx`
