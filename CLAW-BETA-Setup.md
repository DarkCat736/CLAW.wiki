**BETA** is _NOT RECOMMENDED_ for environments where it would be catastrophic to lose data. While most of the time the beta is generally stable, this branch comes with _NO GUARANTEES_, has all the features that are in development, and can generally be very buggy.

___

### Step One: Setting up MySQL

CLAW uses MySQL for it's databases. MariaDB **WON'T WORK**. This is a feature we want to implement in the future because MySQL can be a pain to set up, but until then try using [these guides](https://dev.mysql.com/doc/mysql-installation-excerpt/8.0/en/).

After MySQL is set up, run the following command in a terminal.

```bash
mysql -u root -p
```

Enter the root password when prompted. This should take you into the MySQL admin console. These next commands will set up the database, tables, and process settings for CLAW.

```sql
CREATE DATABASE claw; # You can change the name of the database, but make sure to use that name in the rest of these instructions.
USE claw;
CREATE TABLE accounts (email text, password text, name text, info json);
CREATE TABLE team_projects (id int, name text, data text, authorizedUsers text);
CREATE TABLE assignment_tracker (id INT AUTO_INCREMENT PRIMARY KEY, owner text, permittedUsers text, data text);
```

Enter this next command to create the account CLAW will use to access the database. In the first line, change `claw_password` to a secure password and alter line two with whatever permissions you want to allow CLAW to have on the database. By default this command would grant admin privileges to the `claw_user` account which might be a security risk, ESPECIALLY when using the BETA version of CLAW.

```sql
CREATE USER 'claw_user'@'localhost' IDENTIFIED BY 'claw_password';
GRANT ALL PRIVILEGES ON claw.* TO 'claw_user'@'localhost';
FLUSH PRIVILEGES;
```

You can now enter `exit` to leave the MySQL admin console.

### Step Two: Setting up the CLAW repository

First you need to clone the CLAW repository.

`git clone --branch beta --single-branch https://github.com/DarkCat736/CLAW.git`

_BEFORE CONTINUING MAKE SURE NODE.JS AND NPM IS INSTALLED!_

Next, `cd` into the CLAW directory and run `npm install`. This will retrieve all of CLAW's dependencies.

Now you need to create a `.env` file for CLAW.

1. Create a file called .env in the root CLAW directory
2. Five fields are required - MYSQL_DB_HOST, MYSQL_DB_NAME, MYSQL_DB_USER, MYSQL_DB_PASSWORD, and SERVICE_AVAILABILITY
3. The four MySQL fields are strings, but the Service Availability field is a stringified JSON!
4. Here is an example of a fully completed .env:

```dotenv
MYSQL_DB_USER=claw_user
MYSQL_DB_PASSWORD=claw_password
MYSQL_DB_HOST=localhost
MYSQL_DB_NAME=claw
SERVICE_AVAILABILITY={"checklist":{"available":true},"account":{"available":true},"assignment_tracker":{"available":true}}
```

### Step Three: Running CLAW

Run `node index.js` to start CLAW and then setup is complete! CLAW will now be running on `localhost:9876`.

We use PM2 on the official host to run CLAW so that is something you might want to look into.

_WARNING: If you host CLAW using Apache2, you may have to add to your VirtualHost configuration to allow encoded slashes in URLs (Example fix: `AllowEncodedSlashes NoDecode`). CLAW's authorization API **WILL NOT WORK** and will return 404 errors without these changes._

It is **HIGHLY** recommended that before ever updating CLAW, you check this GitHub repository for an update warning on the readme. Whenever new services or features are implemented they might have required setup steps that will cause your installation to fail if you do not follow.