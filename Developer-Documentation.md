# ProjectIOU Developer Documentation

---

## 1. Introduction

Please visit the [Home Wiki Page](https://github.com/thpauken/CS690-FinalProject-IOU/wiki) for a full description of ProjectIOU's purpose and core features.

**Target Users:**  
Individuals who want to track shared expenses and debts owed to them by others.

---

## 2. Technical Overview

For a detailed breakdown of the tech stack and project architecture, refer to the [Architecture Wiki](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Architecture).

---

## 3. 📁 File & Folder Descriptions

| File/Folder              | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `Program.cs`             | CLI entry point for the application                                        |
| `User.cs`                | Handles user creation, login, and authentication                           |
| `ExpenseRecord.cs`       | Manages creation of expense records and related debt entries               |
| `Debt.cs`                | Manages outstanding debts and their payment status                         |
| `Logins.txt`             | Stores registered usernames and passwords                                  |
| `ExpenseRecords.txt`     | Stores all user-entered expense records                                    |
| `Debts.txt`              | Stores information about all active and paid debts                         |
| `ProjectIOU.Tests/`      | Contains xUnit test files for validating functionality                     |

---

## 4. Automation & CI/CD

> **Note:** Test files are **not yet automated** to run with each pull request.

Developers should manually run all unit tests using the following command **before** submitting a pull request:

```bash
dotnet test

## 5. 🧪 Testing Guidelines

- ✅ **Tests do not automatically run with pull requests.**
- 🔁 **Developers must run tests manually** in:
  - GitHub Codespaces
  - Their local machine
- 🧪 Use `xUnit` to write unit tests for new features or bug fixes.
- 📝 Keep test names descriptive and assert expected behavior.
- 📂 Organize tests clearly by feature or class being tested.

---

## 6. 🔐 Git Workflow & Branching Strategy

- 🔒 The `main` branch is protected from direct changes, especially for new contributors.
- 🌿 All work must be done on a **feature** or **bugfix** branch.
- 📥 Changes must be submitted via a **pull request (PR)**.
- 🧑‍💻 PRs require:
  - ✅ Code review and approval
  - ✅ All unit tests to pass
  - ✅ A clear and descriptive commit message

> **Reminder:**  
> 🚫 Do not push directly to `main`. Always open a PR for collaboration and approval.

---

## 7. 📜 Version History

ProjectIOU follows **Semantic Versioning (SemVer)** using the format: `MAJOR.MINOR.PATCH`

| Type           | Version Example     | When to Use                                |
|----------------|---------------------|--------------------------------------------|
| Major Release  | `v1.0.0 → v2.0.0`   | New features or breaking changes           |
| Minor Update   | `v2.0.0 → v2.1.0`   | Enhancements or major bug fixes            |
| Patch Fix      | `v2.1.0 → v2.1.1`   | Minor bug fixes or small improvements      |

---

## 8. 🚀 Onboarding Checklist for New Developers

- ✅ **Prerequisites:**
  - Review the [Deployment Documentation](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Deployment-Documentation)
  - Ensure your local system meets environment and runtime requirements
- 💻 Perform all development work within **GitHub Codespaces** or a forked repository
- 🧑‍💼 Contact **Thomas Pauken** for:
  - 🔓 Repo access
  - 🛠️ Technical guidance
  - ❓ Project questions or contributions

---