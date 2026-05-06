# 🚀 GCC SHPE & SWE Community Portal

Welcome to the official repository for the Glendale Community College SHPE (and SWE) Chapter website.

## 🌟 Purpose & Goal

This project was born out of a common struggle: finding a meaningful project that attracts real users and provides true professional growth.

1.  **For the Organization:** 
To provide a central hub for students to access information, club resources, and event updates efficiently.

2.  **For the Members:**
To provide future members with a meaningful integration into their first project as collaborators. This is a space where you can contribute to a living codebase, helping you build skills that translate directly to the industry.

---

## 🛠️ Tech Stack

To keep things accessible and focus on core fundamentals, we use:

*   **Frontend:** Vanilla HTML5, CSS3, and JavaScript.

*   **Environment:** Node.js (npm).

*   **APIs:** Google Calendar API integration for events.

---

## 📥 Installation & Setup

Follow these steps to get a local copy of the project running on your machine.

### 1. Prerequisites

Ensure you have **Node.js** and **npm** installed on your computer.

* [Download Node.js here](https://nodejs.org)

### 2. Clone the Repository

Open your terminal/command prompt and run:

```bash
git clone https://github.com[YOUR-USERNAME]/[YOUR-REPO-NAME].git
```

### 3. Navigate to the Directory

```bash
cd [YOUR-REPO-NAME]
```

### 4. Install Dependencies

We use npm to manage our development environment. Run:

```bash
npm install
```

### 5. Start the Project

To view the site locally, run:

```bash
npm start

or 

npm run build
npm run dev
```

---

# 🚀 GCC SHPE & SWE Git Workflow Guide
This document outlines the exact steps for Collaborators and Reviewers to ensure our code remains clean, stable, and professional.

---
## 🛠️ Phase 1: The "Daily Sync" (Every Session)
Before writing any code, you must ensure you are building on the latest version of the project.
1.  **Switch to Main:** `git checkout main`

2.  **Pull Updates:** `git pull origin main`

3.  **Start Task:** Create a branch using the naming convention:
    `git checkout -b feature/[your-name]/[task-name-or-page-name]`

---

## 👩‍💻 Phase 2: The Contributor Cycle (Collaborators)
Follow these steps to submit your work for review.

1.  **Snapshot Work:** `git add .` -> `git commit -m "Brief description of update"`

2.  **Push to Cloud:** `git push -u origin feature/[name]/[task]`

3.  **Create Request:** `gh pr create --fill`

4.  **Wait for Approval:** Use `gh pr status` to check progress.

---

## 👑 Phase 3: The Reviewer Workflow (Project Heads)
Reviewers manage the "Traffic" to prevent code collisions.

1.  **List PRs:** `gh pr list`

2.  **Checkout & Diff:** `gh pr checkout <ID>` -> `gh pr diff`

3.  **Approve or Comment:**
    *   **Pass:** `gh pr review --approve -b "LGTM!"`
    *   **Fail:** `gh pr review --comment -b "Please fix [X] on line [Y]."`

4.  **The Final Merge:** `gh pr merge <ID> --merge --delete-branch`

---

## 🚦 Phase 4: Traffic Control (The "Skip and Fix" Scenario)
**Scenario:** Person A's PR **fails** review and needs fixes, but Person B is **ready** with clean code. We do not block the project for fixes.

### 1. The Skip

*   **Person A** moves to the "Fixing Area" to work on their code.
*   **Reviewer** merges **Person B** (and others) immediately.
*   *Impact:* The `main` branch has moved forward. Person A is now "Behind."

### 2. The Fix (Person A)

*   **Person A** makes changes on their existing branch.

*   **Person A** pushes updates: `git add .` -> `git commit` -> `git push`.

*   **Reviewer** provides the final **Approval** once the fix is verified.

### 3. The Catch-Up (Person A)

*   Now that Person A is fixed AND approved, they must **Rebase** (see Phase 5) to include all work merged while they were fixing.
*   Only after rebasing is Person A merged into `main`.

---

## 🔄 Phase 5: The "Merge Train" (Rebasing)

When one person merges, **everyone else is now behind.**
1.  **Update local main:** `git checkout main` -> `git pull origin main`

2.  **Move your branch forward:** `git checkout feature/[name]/[task]`

3.  **Rebase:** `git rebase main`

4.  **Handling Conflicts:** If Git stops due to a conflict:
    *   Open the files and manually choose which code to keep.
    *   `git add .`
    *   `git rebase --continue` (Repeat until the rebase is finished)

5.  **Force Update:** `git push --force-with-lease`

---

## 🔄 Phase 6: Reviewers who are also Collaborators
To lead by example, Project Heads follow the same safety rules:

1.  **Submit your PR** as a standard Collaborator.

2.  **Assign a Peer Reviewer** (another Lead) to check your work.

3.  **Wait for Approval:** Never merge your own code without a second pair of eyes.

---

## ⚠️ Universal Safety Rules

*   **Never push directly to main.** All code enters via Pull Request.

*   **Quality = Speed:** Clean code merges first. Broken code waits and rebases.

*   **Pull/Rebase often:** This prevents giant merge conflicts at the end.

*   **Cleanup:** After your PR is merged, run `git checkout main` and `git pull` to start fresh

---

## 📅 Project Timeline (2026)

*   **May:** HTML Structure & Fundamentals.

*   **June:** CSS Styling, Flexbox, and Grid.

*   **July:** JavaScript Logic & API Integration.

*   **August:** Final Polish & Duo Deployment.

---

## 📝 A Note to Collaborators

Every professional started exactly where you are. This project is a safe space to learn, make mistakes, and build something that helps our community. If you get stuck, reach out—we grow together.

---
© 2026 GCC SHPE & SWE Chapter
