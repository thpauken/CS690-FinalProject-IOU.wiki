# Welcome to the CS690-FinalProject-IOU wiki!

# <u>**Project Scenario: A Day in the Life of Jamie**</u>

**Morning**<br>
Jamie grabs a coffee and looks at the receipt from last night's dinner with friends. They promised to split the bill, but Jamie ended up paying for everyone. "I need to remind them to send me their share," Jamie mutters, folding the receipt into a wallet already cluttered with others. 

**Late Morning**<br>
At work, Jamie gets a text from a roommate: “Hey, did you pay the internet bill? I’ll send you my share later.” Jamie thinks about it and realizes they already paid last week. They reply, “Yeah, I did. But don’t forget you still owe me for groceries too.”
The roommate sends a thumbs-up emoji. Jamie sighs, thinking about how often they forget who owes what.

**Lunch**<br>
During lunch, Jamie scrolls through a group chat with their friends. Someone asks, “Who paid for the concert tickets again? Was it Jamie?” Another friend chimes in: “I think I sent you the money already, right?”
Jamie opens their banking app to check and quickly loses track of all the transactions. “There has to be an easier way to keep this straight,” Jamie thinks.

**Afternoon**<br>
After work, Jamie stops by the store to grab snacks for the apartment. While waiting in line, they wonder if their roommate will actually pay them back this time. “I always end up covering more than I should,” Jamie mutters.

**Evening**<br>
Back home, Jamie tries to reconcile the bills for the apartment. There’s a stack of receipts, random Venmo payments, and unanswered texts. Frustrated, Jamie decides to call it a night, thinking, “I need a better way to track this stuff.”


# Business Requirement

We are creating an application to track financial balances between individuals. The application aims to reduce the likelihood of missed repayments by 90% and provide clear records of shared expenses, improving accountability in cost-sharing arrangements.

# Use Cases

## UC0: Logging Into the Application: 
Users should be able to log into the application for a secure experience. 
* FR1:

## UC1: Creating Expense Records
Create expense records to track payments made for shared costs.
[Prototype](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Prototype#expense-records)
### Functional Requirements:
* FR1: [Log in and create new expense records with custom names.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/1)
* FR2: [Expense records can split expenses evenly, or assigned varied amounts owed to individuals.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/2)
* FR3: [Add users who owe money to the expense records, and amounts.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/3)  
* FR4: [Ability to save, view, edit, delete the expense records.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/4)
* FR5: [Store payments as "unpaid" by default, and offer ability to update to "paid".](https://github.com/thpauken/CS690-FinalProject-IOU/issues/5)
* FR6: [Store the date each payment was settled, for reporting.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/6)

* NFR1: [User interface should be easy to navigate, forward and backward in the workflow.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/7) 
* NFR2: [User interface should be simple and easy to read](https://github.com/thpauken/CS690-FinalProject-IOU/issues/8)
* NFR3: [User interface should handle errors in a clear manner, giving the user clear feedback if they provide an unacceptable input, and allow users to re-enter the input.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/9)
* NFR4: [The codebase should be formatted consistently for easy readability and maintenance.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/10)
* NFR5: [System should be easy to install and run from the command line interface on Windows or Mac. Should not take users more than 20 minutes to be up and running.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/11)
* NFR6: [Creating a new expense report should take an experienced user no more than 1 minute.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/13)


## UC2: Outstanding Debts
User should be able to see a clear list of payments they still owe other users, and other users owe them.
[Prototype](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Prototype#outstanding-debts)
### Functional Requirements:
* FR1: [View list of amounts owed by, or owed to the user.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/14)
* FR2: [Ability to mark debts as "paid" directly from this outstanding debts interface.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/15)

* NFR1: [User interface should be easy to navigate, forward and backward in the workflow.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/7) 
* NFR2: [User interface should be simple and easy to read](https://github.com/thpauken/CS690-FinalProject-IOU/issues/8)
* NFR3: [User interface should handle errors in a clear manner, giving the user clear feedback if they provide an unacceptable input, and allow users to re-enter the input.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/9)
* NFR4: [The codebase should be formatted consistently for easy readability and maintenance.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/10)
* NFR5: [System should be easy to install and run from the command line interface on Windows or Mac. Should not take users more than 20 minutes to be up and running.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/11)
* NFR6: [Finding a list of the user's unpaid debts should take an experienced user no more than 30 seconds.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/16)


## UC3: Payment Reporting
User can view and search payment histories:
[Prototype](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Prototype#reporting-tool)
### Functional Requirements:
* FR1: [A reporting interface that lists payments made and received.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/17)
* FR2: [Searching feature for payments by date, user, or expense record.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/18)

* NFR1: [User interface should be easy to navigate, forward and backward in the workflow.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/7) 
* NFR2: [User interface should be simple and easy to read](https://github.com/thpauken/CS690-FinalProject-IOU/issues/8)
* NFR3: [User interface should handle errors in a clear manner, giving the user clear feedback if they provide an unacceptable input, and allow users to re-enter the input.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/9)
* NFR4: [The codebase should be formatted consistently for easy readability and maintenance.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/10)
* NFR5: [System should be easy to install and run from the command line interface on Windows or Mac. Should not take users more than 20 minutes to be up and running.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/11)


## Constraints: 
* This application must use dotnet version 8
* This application will use a console project as the user interface


## [Prototype Page](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Prototype#main-menu)