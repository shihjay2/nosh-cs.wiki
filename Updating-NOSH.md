Updating NOSH is similar to installing NOSH for the first time.  There are two methods, depending on how you installed NOSH the first time.

### Version 1.8.0 and higher
NOSH ChartingSystem is now updated automatically by comparing its version to the most current commit/version on GitHub (shihjay2/nosh-core).  Any updates will automatically be installed and processed in the background.  The updates are run nightly based on the frequency of the noshbackup cron.d script (default is set to every night at midnight).

### Prevent updates from running automatically.
If you have your own specialized code in NOSH ChartingSystem, there may be a chance that the automatic updates will overwrite your own code.  To prevent this from happening, remove the following line from the noshbackup file (located in the root directory for NOSH):

<code>wget --no-check-certificate -O - -q -t 1 localhost/nosh/update_system</code>

### Update Apache configuration file if you are not able to run FHIR API commands.

**Step 1:** To get this script, go to any directory of your choosing in the server when you have installed NOSH Charting system.

**Step 2:** In the terminal window, type in <code>wget https://raw.github.com/shihjay2/nosh-cs/master/updateapacheconf.sh</code>.  This will download the BASH script that will grab update the configuration files for the Apache web server.

**Step 3:** Make sure the script is executable.  <code>chmod +x updateapacheconf.sh</code>

**Step 4:** Run the script as root.  <code>sudo bash updateapacheconf.sh</code>

### Repairing the update script
Very occasionally, there may be an update that prohibits further processing to the update script (usually due to a script error).  If that occurs, make sure you have the updaterepair.sh script in your server and run it.

**Step 1:** To get this script, go to any directory of your choosing in the server when you have installed NOSH Charting system.

**Step 2:** In the terminal window, type in <code>wget https://raw.github.com/shihjay2/nosh-cs/master/updaterepair.sh</code>.  This will download the BASH script that will grab the latest update script in GitHub.

**Step 3:** Make sure the script is executable.  <code>chmod +x updaterepair.sh</code>

**Step 4:** Run the script as root.  <code>sudo bash updaterepair.sh</code>

### Upgrading PHP if using Ubuntu 12.04
NOSH ChartingSystem requires PHP 5.4 or greater.  If you are using Ubuntu 12.04 LTS, there is a pretty good chance that you are running PHP 5.3 and you need to either upgrade to 14.04 LTS (which is highly recommended due to security updates) or add a PPA as such:

<code>sudo add-apt-repository ppa:ondrej/php5</code> then 

<code>sudo apt-get update</code> then

<code>sudo apt-get upgrade</code>
