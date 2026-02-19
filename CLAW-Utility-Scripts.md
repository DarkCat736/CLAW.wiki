These are instructions on how and when to use the helper scripts CLAW provides under the `/utils` directory.

## update_checklist_user_data_to_base64.js
If you used CLAW before the update to storing data in Base64 format, all data in your database will be corrupted when you update to the latest version.

You can use this script to automatically update checklist user data to the new format.

**TO USE THIS TOOL:**

1. Ensure that there is a `.env` file in the `/utils` directory that contains the same MySQL database information as the main `.env` CLAW uses.
2. Make sure that the `info` column in the MySQL `accounts` database has been converted to the `json` column type.
3. Use node to run the script. _(For example: `node utils/update_checklist_user_data_to_base64.js`)_
4. Read the warnings when you run the script **VERY CAREFULLY!** Once you hit `ENTER` irreversible changes will occur unless you have a backup of your database.