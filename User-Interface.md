This application will be created as a .NET solution and run by the user via the command line interface.

* User starts the application
  * User creates an account or logs in

* Select mode: 
  * `Expense Records`
    * Select action: 
      * `Create new expense`
        * Select record type:
          * `Split Evenly`
            * User inputs record name
            * User inputs names of Person(s) splitting expense
          * `Manually split`
            * User inputs Person(s) and owed amounts manually as tuples
      * `View or Edit expense`
        * User inputs record name
        * Select record action:
          * `Edit record`
            * User selects Debt record
              * User updates PaymentStatus
          * `Delete Record`
              * User selects: Are you sure?
                * Yes
                  * record is deleted
                * No
                  * Return to select action screen
          * `Go Back`
            * Return to select action screen
      * User can enter "end" to return to mode selection screen.

  * `Outstanding Debts`
    * A list of unpaid debt records is displayed
    * User can see name of expense record, owning person, and amount for each debt record
    * User may enter the line of unpaid debt record to update to "Paid" status.
      * User Selects: Would you like to update this debt to "Paid" status?
        * `Yes`
          * Updates debt to paid status, returns user to list of unpaid debt records
        * `No`
          * returns user to list of unpaid debt records
    * User can type "End" from list of unpaid debt records to exit back to mode selection screen. 

  * `Reporting Tools`
    * User Selects 1 of 3 search criteria: 
      * `Date`
        * User inputs "from" date to start search
        * Screen displays list of payments between input date and today. Screen displays expense record associated with each payment, Person, and payment date.
        * User can scroll downward to see full list. 
        * User may enter "End" at any time to return to search criteria screen.
      * `User`
        * User inputs Person name
        * Screen displays list of payments made by input Person. Screen displays expense record associated with each payment, Person, and payment date.
        * User may enter "End" at any time to return to search criteria screen.
      * `Expense record`
        * User inputs name of expense record to search
        * Screen displays list of payments made from within selected expense record. Screen displays expense record associated with each payment, Person, and payment date.
        * User may enter "End" at any time to return to search criteria screen.
    * User may enter "end" at any time to return to mode selection screen.
     