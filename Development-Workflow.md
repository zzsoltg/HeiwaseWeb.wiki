# 📘 HeiwaseWeb Development Guidelines

Welcome to the `HeiwaseWeb` contributor guidelines. This document outlines the standards, workflows, and best practices required to ensure a smooth, high-quality development lifecycle. Adherence to these protocols is mandatory for all contributors.

## 1. Project Management & Planning

The `HeiwaseWeb` project utilizes Agile methodologies with a strong emphasis on **Kanban** principles. Development phases are systematically structured into Milestones, Epics (Issues), and Sub-Issues.

### 1.1 Prerequisites

To participate in the planning phase, contributors must have access to:

* The official **GitHub Project**: `HeiwaseWeb`.

* The repository's **Issues** and **Pull Requests** modules.

### 1.2 Issue Taxonomy

Every development task must be tracked via an Issue or a Sub-Issue. We categorize our work into three primary types:

| Type | Description | 
| ----- | ----- | 
| 🚀 **feature** | New functionalities or enhancements to existing features. Must be grouped under Epics and Milestones. | 
| 🐛 **bug** | Unintended behavior or defects. Can be created independently outside of Milestones. | 
| 📚 **documentation** | Updates to wikis, readmes, or inline code documentation. Has to be made at the end of every Milestone. | 

### 1.3 Issue Lifecycle and Initialization

When creating or triaging an Issue/Sub-Issue, the following metadata must be strictly defined:

* **Assignee:** The developer responsible for the task.

* **Labels:** Appropriate categorization tags.

* **Relationships:** Parent/Child or blocking dependencies (if applicable).

> \[!IMPORTANT\]
> **Workflow Constraints**
>
> * All newly created Issues must be placed in the `Backlog` column of the `HeiwaseWeb` project.
>
> * **Work-In-Progress (WIP) Limit:** Only the **Milestone's Epics (and their associated Sub-Issues) that is currently in progress** is permitted to be in the `Ready` status, and only **one Epic** and **one of its Sub-Issues** is permitted to be `In Progress` at any given time to maintain focus and delivery speed.
>
> If one branch solves two Sub-Issues or Epics at the same time, the Issues should be linked as _Related to_ with each other, and each of the can be moved to the `In Progress` stadium.
>
> * After placing the Issue to the `Ready` column, each Issue and Sub-Issue needs to get a priority level, which is `P0`, `P1` and `P2` in severity order respectively. Also a task size needs to be estimated.

## 2. Issue Standard Format

To ensure clarity and uniform understanding across the team, every Issue must follow the standardized template below.

```
### 📖 Story
As a `<ROLE>`, I want to `<GOAL>`, so that `<REASON>`.

### 📋 Description
Provide comprehensive technical details, context, and any relevant constraints for the task.

### ✅ Acceptance Criteria (AC)
Given `<RESOURCE/CONTEXT>`,
When `<ACTION IS PERFORMED>`,
Then `<EXPECTED RESULT>`.

> *Note: Define multiple AC blocks if necessary to cover edge cases.*

### 🏁 Definition of Done (DoD)
- [ ] Criteria 1 implemented and tested.
- [ ] Criteria 2 verified.

```

## 3. Development Workflow

### 3.1 Technical Prerequisites

Before writing code, ensure you have:

* Proper access rights to the planning tools.

* A fully configured **Azure Account** and **Entra ID**.

* Authorized branch creation and PR submission privileges.

### 3.2 Starting Work (Kanban)

When you begin development on a task:

1. Move the task **and its parent Epic** to the `In Progress` column.
2. Sign the starting date, and give it an estimate story point.
3. Create your working branch from the latest `master` and link it directly to the active task.

### 3.3 Branching Strategy

We enforce a strict naming convention for all branches. **Direct pushes to the `master` branch are strictly prohibited.**

| Prefix | Example | Use Case | 
| ----- | ----- | ----- | 
| `feature/` | `feature/user-authentication` | Developing new features. | 
| `bugfix/` | `bugfix/login-crash` | Resolving standard bugs. | 
| `docs/` | `docs/api-endpoints` | Documentation updates. | 
| `hotfix/` | `hotfix/production-outage` | Urgent fixes for production environments. | 

*Commit messages must be concise, descriptive, and accurately reflect the changes made.*

## 4. Pull Requests & Integration

Code integration is handled exclusively through Pull Requests (PRs).

### 4.1 PR Creation Requirements

* **Metadata:** Every PR must have an **Assignee** and appropriate **Labels**.

* **Project Tracking:** The PR must be linked to an active Milestone and added to the `HeiwaseWeb` project in the `In Review` status.

* **Task Synchronization:** The corresponding Sub-Issue must also be moved to `In Review`. Give the task a closing date.

* *Note: Assigning a specific Reviewer and writing a detailed PR description are optional, though highly encouraged.*

### 4.2 Merge Criteria

To maintain the integrity of the `master` branch, the following rules apply:

1. **Pipeline Success:** Merging is strictly blocked until all CI/CD pipelines have run successfully.

2. **Squash Merging:** Only **Squash and Merge** is permitted to keep the commit history clean and linear.

> \[!WARNING\]
> **Hotfix Protocol**
> Hotfixes do not require a pre-existing Issue for rapid response. However, **they must still be integrated via a Pull Request** and successfully pass all pipeline checks to prevent catastrophic regressions.

## 5. Release & Versioning

The project utilizes Semantic Versioning for its releases. A new version number is generated and published automatically after **every successful merge**.

**Format:** `vX.Y.Z-suffix`

| Component | Trigger | Description | 
| ----- | ----- | ----- | 
| **X** (Major) | Breaking Changes | Incremented when incompatible API changes are introduced. | 
| **Y** (Minor) | Enhancements | Incremented when backward-compatible features are added. | 
| **Z** (Patch) | Chores/Fixes | Incremented for backward-compatible bug fixes or minor updates (e.g., docs). | 

### 5.1 Pre-release Suffixes

* **`-alpha`**: Denotes an internal, unstable state prior to formal publishing.

* **`-beta`**: Denotes a development state that has been published for broader testing.