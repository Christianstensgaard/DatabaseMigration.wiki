# Rollback Handling
A shell script is provided to generate rollback SQL scripts. To use the script, follow these steps:

Make the script executable by running:

***
**bash**
`chmod +x rollback.sh`
* Execute the script with the appropriate parameters:
***
**bash**
`./rollback.sh`
* a. The script accepts the following input parameters:
***
* -t for the title of the SQL script.
* -f for specifying the SQL files to be included in the rollback.

# Example usage:
bash
`./rollback.sh -t "callbackScript" -f "product_rollback" -f "productRatings_rollback"`
This will generate a callbackScript.sql file, which can be used to perform the rollback for the specified tables.

Once the script is generated, run it in the appropriate chain used for the product rollback process.
