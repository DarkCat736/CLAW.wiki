Here you will find warnings you need to beware of when updating the PROD version of CLAW, along with what actions to take for them.

## Updating from v0.1.1 to v0.2.1

This update brought an overhaul in how data was stored for the checklist service. All user inputted fields in the user data JSON are expected to be encoded in Base64. This is to ensure escape characters aren't an issue for data transfer. Along with this change, the MySQL database `info` column in the `accounts` database is now expected to be the `JSON` type.

The checklist service also now uses WebSockets for server communication instead of http requests. This shouldn't create any issues, but if there is an issue that you can't figure this might be something you want to look into.

**UPDATE INSTRUCTIONS:**

1. Open the MySQL console using `mysql -u root -p` and run two commands: `use claw;` (change the name of the database to whatever name you used) and `ALTER TABLE accounts MODIFY COLUMN info json;`
2. Exit the MySQL console.
3. **SHUT DOWN CLAW FROM USER ACCESS!** This means shutting down the node program to ensure user interaction doesn't interfere with the next steps.
4. Navigate to your CLAW directory and run `git pull`. This will update your installation to the latest version.
5. Run `cd utils` to navigate to the newly installed utilities folder. Here you need to create a `.env` file containing most of the same information as your regular CLAW `.env`. It should look something like this:
```dotenv
MYSQL_DB_USER=claw_user
MYSQL_DB_PASSWORD=claw_password
MYSQL_DB_HOST=localhost
MYSQL_DB_NAME=claw
```
6. Run `node update_checklist_user_data_to_base64.js`. Read the warnings when you run the script **VERY CAREFULLY!** Once you hit `ENTER` irreversible changes will occur unless you have a backup of your database (which is always _**HIGHLY**_ recommended).
7. Run `npm install` and then start CLAW again. It should now be fully operational and updated.