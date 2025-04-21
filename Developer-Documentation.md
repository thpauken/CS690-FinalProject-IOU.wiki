# 📘 ProjectIOU Developer Documentation

---

## 1. 🧭 Introduction

Please visit the [Home Wiki Page](https://github.com/thpauken/CS690-FinalProject-IOU/wiki) for a full description of ProjectIOU's purpose and core features.

**Target Users:**  
Individuals who want to track shared expenses and debts owed to them by others.

---

## 2. ⚙️ Technical Overview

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

## 4. 🔄 Automation & CI/CD

> **Note:** Test files are **not yet automated** to run with each pull request.

Developers should manually run all unit tests using the following command **before** submitting a pull request:

```bash
dotnet test