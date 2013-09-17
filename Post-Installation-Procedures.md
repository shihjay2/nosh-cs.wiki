Now that you have installed NOSH for the first time, type in <code>http://localhost/nosh</code>.

You will be presented with a page called "Welcome to the NOSH ChartingSystem Installation".  Fill out all the required fields and then press "Install NOSH ChartingSystem" to begin.  If installation is successful, you will be logged in as <code>admin</code> and you can begin administering NOSH.

### 1.  Why does the installation take so long after I press the button.  Is it dead?
Depending on some systems, especially on older machines, installation can take some time as the installation procedure is creating database tables, loading and inserting data (especially the medications database which is very large), and configuring default values so that NOSH is functional from the first load.  Bottom line: don't worry about the wait.  It will be well worth it.

### 2.  Why do I need a Gmail account to install NOSH?
NOSH uses the Google mail SMTP (Simple Mail Transfer Protocol) through SSL ([Secure Sockets Layer](http://en.wikipedia.org/wiki/Secure_Socket_Layer)) to send any messages to patients as well as sending faxes, if you use one of the supported online fax programs for NOSH.  Through SSL, messages are encrypted, so they are secure.  Furthermore, messages sent to the patient do not include any personal health information.  Examples of messages sent by NOSH include patient appointment reminders and notifications to patients that they have a patient portal message in their inbox (such as lab results).