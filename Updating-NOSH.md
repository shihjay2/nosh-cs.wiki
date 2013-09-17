Updating NOSH is similar to installing NOSH for the first time.  There are two methods, depending on how you installed NOSH the first time.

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