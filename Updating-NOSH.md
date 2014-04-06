Updating NOSH is similar to installing NOSH for the first time.  There are two methods, depending on how you installed NOSH the first time.

### Version 1.8.0 and higher
NOSH ChartingSystem is now updated automatically by comparing its version to the most current commit/version on GitHub (shihjay2/nosh-core).  Any updates with automatically processed in the background.  The updates are run nightly based on the frequency of the noshbackup cron.d script (def###ault is set to every night at midnight).

### Repairing the update script
Very occasionally, there may be an update that prohibits further processing to the update script (usually due to a script error).  If that occurs, make sure you have the updaterepair.sh script in your server and run it.

**Step 1:** To get this script, go to any directory of your choosing in the server when you have installed NOSH Charting system.

**Step 2:** In the terminal window, type in <code>wget https://raw.github.com/shihjay2/nosh-cs/master/updaterepair.sh</code>.  This will download the BASH script that will grab the latest update script in GitHub, thus repairing your NOSH automatic update script.

**Step 3:** Make sure the script is executable.  <code>chmod +x updaterepair.sh</code>

**Step 4:** Run the script as root.  <code>sudo bash updaterepair.sh</code>
 

### Ubuntu PPA
**Step 1:** In the terminal window, type in <code>sudo apt-get update</code> to ensure the latest bedroom listing for NOSH is in your Ubuntu install.

**Step 2:** Type in <code>sudo apt-get install nosh-cs</code> to update NOSH.

**Step 3:** In your server's browser, type in <code>http://localhost/nosh</code> to complete the update process.  Ensure you do not have anything else after "nosh", like index.php as this may skip to update process and cause database errors on the system.  To fix the errors, you just have  to enter in the command above.

### Manual Method
**Step 1:** [Download the latest file from GitHub](https://github.com/shihjay2/nosh-cs/archive/master.zip).

**Step 2:** Unzip the file to a directory of your choice.

**Step 3:** Go to the “nosh-cs” directory that was just created and type,
<code>sh install.sh</code>

**Step 4:** In your server's browser, type in <code>http://localhost/nosh</code> to complete the update process.  Ensure you do not have anything else after "nosh", like index.php as this may skip to update process and cause database errors on the system.  To fix the errors, you just have  to enter in the command above.