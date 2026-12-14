# CS331-Project-Deliverable-3
## Notes Regarding Assumptions/Schema Changes
- In the `CUSTOMER` table, the `EMAIL` column was not made unique to account for certain scenarios such as
     - One person is billed for multiple `CUSTOMER` ids (possibly for different addresses) and thus uses the same email for multiple accounts
     - Two customers living at separate addresses share the billing email address
-   In the `CUSTOMER` table, the `ADDRESS` column is nullable to account for the scenario that a `CUSTOMER` is in the middle of moving or otherwise doesn't have a set address yet
-   In the `HUB` table, the `INSTALL_DATE` column has been renamed from the provided schema's `DATE` to reduce confusion with SQL's `DATE` data type
-   In the `HUB` table, the `PID` column is nullable to allow situations where a `CUSTOMER` owns a `HUB` but has not yet subscribed it to a `PLAN`
-   In the `DEVICE` table, the `STATUS` column is assumed to only represent whether a `DEVICE` is **online** or **offline**. So, a `TINYINT(1)` data type has been given to the column to have **online** be represented by a `1` or `TRUE` and **offline** be represented by a `0` or `FALSE`
-   In the `READING` table, the `READ_TYPE` column has been renamed from the provided schema's `READSTATUS` for increased clarity of the attribute's meaning
-   In the `EVENT` table, the `E_TIMESTAMP` column has been renamed from the provided schema's `TIMESTAMP` to reduce confusion with SQL's `TIMESTAMP` data type
-   In the `THERMOSTAT` table, the columns `MINTEMP` and `MAXTEMP` are nullable due to an assumption that the attributes represented the min/max **recorded** temperature. If a `THERMOSTAT` has just been installed, it does not have any temperature readings, so `MINTEMP` and `MAXTEMP` should be `NULL`
-   There can only be 3 records inside of the `PLAN` table, corresponding to the **Basic**, **Premium**, and **SecurityPlus** plans described in the project description
      - The only situation in which there may not be 3 records is if plans are being modified and therefore need to be removed/inserted again
 
## Note Regarding Timestamp and Date Formats
- Due to the VSCode MySQL extensions we used during this project, the `TIMESTAMP` and `DATE` values in tables are displayed in a weird manner. After doing some research on the issue, it seems that this is caused by MySQLTools using some kind of underlying Node.js code that converts the SQL format of these data types into its own format, hence messing up the format. We could not find a way to fix this within the MySQLTools extension and had not attempted using other extensions in order to save time. The underlying values should still be in the correct format until Node.js changes them.

## Other Notes
- We were not able to implement a UI for this project, so all functionality exists only through running SQL statements in a code editor.
- We assumed that the project description's "user guide" and "printout of usage" were the same thing, so it has been submitted on Canvas as the user guide to our application.
- The source code submitted on Canvas may slightly differ as it has been made in a Google Document prior to our project demo, during which we changed up the values inside of our SQL statements to demonstrate our project to the TA.
