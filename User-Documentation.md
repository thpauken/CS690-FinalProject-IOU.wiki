# User Documentation for Project IOU

## Overview

**Project IOU** is a command-line application designed to help users track payments owed between friends — commonly referred to as "I Owe Yous" (IOUs). This guide explains how to navigate the application's menus and use its features effectively.

---

## Getting Started

### Run the Application

Launch the application by running the `.dll` file using the terminal.  
See the [Deployment Documentation](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Deployment-Documentation) for installation and setup instructions.

### Welcome Screen

Upon launching the application, you will see the following:

<pre>
> Log in
  Create Account
  Quit 
</pre>


---

## Menu Navigation

### 1. Log In

- Enter your **username** and **password** when prompted.
- If credentials are correct, you'll proceed to the **Main Menu**.
- If credentials are incorrect or no account exists, an error message will appear.

---

### 2. Create Account

- Enter a unique **username** and **password**.
- If the username already exists, you'll be prompted to choose another.
- After account creation, you’ll be taken to the **Main Menu**.

---

## Main Menu

After successfully logging in or creating an account, you will see:
<pre>
> Expense Records
  Outstanding Debts
  Payment Reporting
  Go Back
</pre>
---

### Expense Records

Select this to manage your expense records. You’ll be presented with:
<pre>
> Create a new expense record
  Delete an expense record
  Go Back
</pre>
#### Create a New Expense Record

- Choose a name for your expense record
- Add debts by entering the **name** of the person and the **amount** they owe.
- Type `done` when finished adding debts.
- The expense record and debts will be saved automatically.

#### Delete an Expense Record

- View a numbered list of existing records.
- Select the record you'd like to delete
- Confirm deletion by selecting "Yes"
- The selected record and all associated debts will be deleted.

---

### 2. Outstanding Debts

- View a list of debts **owed to you**.
- If there are unpaid debts, they will be listed with their amounts and debtors.
- To mark a debt as paid:
  - Select the debt from the outstanding debts list
  - Confirm by selecting "Yes, mark as paid"
  - Select `No, go back` to go back to the **Main Menu**.

---

### 3. Payment Reporting Activity

Selecting this activity will display to the user a list of debts paid to them. 
Example: 
<pre>
Paid Debts previously owed to you:

Person: sam
Expense Record: florida
Amount Paid: 100
Paid Date: 2025-04-14
-------------------------------------
Press 'Enter'to go back to the main menu
</pre>
---

### 4. Quit

- Select option `Quit` to safely exit the application.

---

## Notes

- All data is stored in the following text files within the application directory:
  - `logins.txt`
  - `ExpenseRecords.txt`
  - `Debts.txt`
- **Do not** manually delete or modify these files. Doing so may corrupt your data.

---

This documentation covers all current features available in **Project IOU v2.0.0**.
Stay tuned for updates and future enhancements!