# 📘 User Documentation for Project IOU

## 🧾 Overview

**Project IOU** is a command-line application designed to help users track payments owed between friends — commonly referred to as "I Owe Yous" (IOUs). This guide explains how to navigate the application's menus and use its features effectively.

---

## 🚀 Getting Started

### ▶️ Run the Application

Launch the application by running the `.dll` file using the terminal.  
See the [Deployment Guide](../wiki/Deployment-Guide) for installation and setup instructions.

### 👋 Welcome Screen

Upon launching the application, you will see the following:

<pre>
```
Welcome to IOU! Your expense sharing solution  
Choose an option (1 or 2)  
1. Log in  
2. Create Account  
```
</pre>


---

## 🧭 Menu Navigation

### 🔐 1. Log In

- Select option `1` to log in.
- Enter your **username** and **password** when prompted.
- ✅ If credentials are correct, you'll proceed to the **Main Menu**.
- ❌ If credentials are incorrect or no account exists, an error message will appear.

---

### ✍️ 2. Create Account

- Select option `2` to create a new account.
- Enter a unique **username** and **password**.
- If the username already exists, you'll be prompted to choose another.
- After account creation, you’ll be taken to the **Main Menu**.

---

## 📂 Main Menu

After successfully logging in or creating an account, you will see:
<pre>
```
Welcome. Please choose a mode:
	1.	Expense Records
	2.	Outstanding Debts
	3.	Reporting Activity
	4.	Quit
```
</pre>
---

### 💸 1. Expense Records

Select this to manage your expense records. You’ll be presented with:
<pre>
```
Do you want to:
	1.	Create a new expense record
	2.	Delete an expense record
```
</pre>
#### ➕ Create a New Expense Record

- Enter a name for the expense record.
- Add debts by entering the **name** of the person and the **amount** they owe.
- Type `done` when finished adding debts.
- The expense record and debts will be saved automatically.

#### 🗑️ Delete an Expense Record

- View a numbered list of existing records.
- Enter the number of the record you'd like to delete.
- Confirm deletion by typing `yes`.
- The selected record and all associated debts will be removed.

---

### 💼 2. Outstanding Debts

- View a list of debts **owed to you**.
- If there are unpaid debts, they will be listed with their amounts and debtors.
- To mark a debt as paid:
  - Enter the number corresponding to the debt.
  - It will be marked as `"Paid"` in the system.
- Type `return` to go back to the **Main Menu**.

---

### 📊 3. Reporting Activity

This feature is currently **not implemented**.  
You will see the following message:

<pre>
```
Reporting Activity is not implemented yet.
```
</pre>
---

### ❌ 4. Quit

- Select option `4` to safely exit the application.

---

## 🗃️ Notes

- All data is stored in the following text files within the application directory:
  - `logins.txt`
  - `ExpenseRecords.txt`
  - `Debts.txt`
- ⚠️ **Do not** manually delete or modify these files. Doing so may corrupt your data.

---

This documentation covers all current features available in **Project IOU v1.0.0**.
Stay tuned for updates and future enhancements!