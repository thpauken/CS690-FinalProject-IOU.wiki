This application will be created as a .NET solution and run by the user via the command line interface.

* User starts the application
  * User creates an account or logs in

* Select mode: 
  * `Expense Records`
    * Select action: 
      * `Create new expense`
            * User inputs record name
            * User inputs Person(s) and owed amounts manually as tuples
      * `Delete Expense`
        * User chooses expense record
          * `Delete Record`
              * User selects: Are you sure?
                * Yes
                  * record is deleted
                * No
                  * Return to select action screen
          * `Go Back`
            * Return to select action screen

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

  * `Payment Reporting`
    * User is presented with a list of payments made to them
     