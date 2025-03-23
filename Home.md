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

## UC1: Logging Into the Application: 
Description: Users should be able to log into the application for a secure and personalized experience.
[Prototype](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Prototype#login-screen)
* FR13: [System should allow new users to create an account](https://github.com/thpauken/CS690-FinalProject-IOU/issues/21)
* FR1: [User enters a username and password to access the application](https://github.com/thpauken/CS690-FinalProject-IOU/issues/19)
* NFR8: [Application should be scalable to multiple users](https://github.com/thpauken/CS690-FinalProject-IOU/issues/22)

## UC2: Creating Expense Records
Description: Users can create expense records to track payments made for shared costs.
[Prototype](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Prototype#expense-records)
### Functional Requirements:
* FR2 [Create new expense records with custom names.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/1)
* FR3: [Expense records can split expenses evenly, or assigned varied amounts owed to individuals.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/2)
* FR4: [Add users who owe money to the expense records, and amounts.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/3)  
* FR14: [Expense records should store creating user](https://github.com/thpauken/CS690-FinalProject-IOU/issues/23)
* FR10: [Payment amounts should be stored as "Unpaid" by default](
https://github.com/thpauken/CS690-FinalProject-IOU/issues/20)
* NFR1: [User interface should be easy to navigate](https://github.com/thpauken/CS690-FinalProject-IOU/issues/7) 
* NFR2: [User interface should be simple and easy to read](https://github.com/thpauken/CS690-FinalProject-IOU/issues/8)
* NFR3: [User interface should handle errors in a clear manner, giving the user clear feedback if they provide an unacceptable input, and allow users to re-enter the input.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/9)
* NFR4: [The codebase should be formatted consistently for easy readability and maintenance.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/10)
* NFR5: [System should be easy to install and run from the command line interface on Windows or Mac. Should not take users more than 20 minutes to be up and running.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/11)
* NFR6: [Creating a new expense report should take an experienced user no more than 1 minute.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/13)


## UC3: Updating Expense Records
Description: Users can update existing expense records
[Prototype](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Prototype#editing-an-existing-record)
* FR5: [User can, view, edit, delete existing expense records](https://github.com/thpauken/CS690-FinalProject-IOU/issues/4)
* FR6: [User can update stored payments to "paid" status](https://github.com/thpauken/CS690-FinalProject-IOU/issues/5)
* FR7: [Store the date each payment was settled, for reporting.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/6)

* NFR1: [User interface should be easy to navigate](https://github.com/thpauken/CS690-FinalProject-IOU/issues/7) 
* NFR2: [User interface should be simple and easy to read](https://github.com/thpauken/CS690-FinalProject-IOU/issues/8)
* NFR3: [User interface should handle errors in a clear manner, giving the user clear feedback if they provide an unacceptable input, and allow users to re-enter the input.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/9)
* NFR4: [The codebase should be formatted consistently for easy readability and maintenance.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/10)
* NFR5: [System should be easy to install and run from the command line interface on Windows or Mac. Should not take users more than 20 minutes to be up and running.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/11)


## UC4: Outstanding Debts
Description: User should be able to see a clear list of payments they still owe other users, and other users owe them.
[Prototype](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Prototype#outstanding-debts)
### Functional Requirements:
* FR8: [View list of amounts owed by, or owed to the user.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/14)
* FR9: [Ability to mark debts as "paid" directly from this outstanding debts interface.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/15)

* NFR1: [User interface should be easy to navigate](https://github.com/thpauken/CS690-FinalProject-IOU/issues/7) 
* NFR2: [User interface should be simple and easy to read](https://github.com/thpauken/CS690-FinalProject-IOU/issues/8)
* NFR3: [User interface should handle errors in a clear manner, giving the user clear feedback if they provide an unacceptable input, and allow users to re-enter the input.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/9)
* NFR4: [The codebase should be formatted consistently for easy readability and maintenance.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/10)
* NFR5: [System should be easy to install and run from the command line interface on Windows or Mac. Should not take users more than 20 minutes to be up and running.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/11)
* NFR7: [Finding a list of the user's unpaid debts should take an experienced user no more than 30 seconds.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/16)


## UC5: Payment Reporting
Description: User can view and search payment histories 
[Prototype](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Prototype#reporting-tool)
### Functional Requirements:
* FR11: [A reporting interface that lists payments made and received.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/17)
* FR12: [Searching feature for payments by date, user, or expense record.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/18)

* NFR1: [User interface should be easy to navigate](https://github.com/thpauken/CS690-FinalProject-IOU/issues/7) 
* NFR2: [User interface should be simple and easy to read](https://github.com/thpauken/CS690-FinalProject-IOU/issues/8)
* NFR3: [User interface should handle errors in a clear manner, giving the user clear feedback if they provide an unacceptable input, and allow users to re-enter the input.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/9)
* NFR4: [The codebase should be formatted consistently for easy readability and maintenance.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/10)
* NFR5: [System should be easy to install and run from the command line interface on Windows or Mac. Should not take users more than 20 minutes to be up and running.](https://github.com/thpauken/CS690-FinalProject-IOU/issues/11)


## Constraints: 
* This application must use dotnet version 8
* This application will use a console project as the user interface


## [Prototype Page](https://github.com/thpauken/CS690-FinalProject-IOU/wiki/Prototype#login-screen)