# Introduction
In order for your NOSH ChartingSystem installation to send appointment reminder and notification emails to your patients, you will first need to set up a dedicated Gmail account with Google.  You can create one here.  Once your Gmail account is created, you will then need to get a "Client ID" and "Client Secret" tied to your NOSH ChartingSystem.  This is done through Google's Oauth2 (OpenID Connect) authentication mechanism.  

# Access the Google Developers Console
The Google Developers Console is available from [https://console.developers.google.com](https://console.developers.google.com).  You need to log in as your Gmail account here.
![](http://noshchartingsystem.com/Google1.png)

# Create a Project
Click on "Create a project...":

![](http://noshchartingsystem.com/Google2e.png)

Name it anything you like (example is NOSH).  Select "Yes" and click on "I agree...", then "Create":
![](http://noshchartingsystem.com/Google3.png)

# Set Credentials
After your NOSH project is created, you'll be presented with the screen below.  On the left hand menu, click on "APIs & auth" and then "Credentials":
![](http://noshchartingsystem.com/Google4.png)

Click on "Add credentials" and select "OAuth 2.0 client ID":
![](http://noshchartingsystem.com/Google5e.png)

Click on "Configure consent screen":
![](http://noshchartingsystem.com/Google6.png)

Fill in the fields as shown below (Email address will be pre-populated to your Gmail account) and press "Save":
![](http://noshchartingsystem.com/Google7e.png)

Fill in the fields as shown below.  Select "Web Application" and name the profile as "NOSH" or anything you like.  Under "Authorized redirect URIs", enter your domain name (ie mynosh.org) where `<Your Domain Name>.com` is in the image below.  Keep the rest of the URL the same.  For instance: `https://mynosh.org/nosh/googleoauth`.  Click "Create":
![](http://noshchartingsystem.com/Google8.png)

You'll be presented with a screen that shows the Client ID and Client Secret.  Close the dialog box and you'll be presented with a list of profiles.  Click on the Download icon on the right hand side.  You will then save this .json file on your computer.  Remember where you saved it because you'll need to upload it next!
![](http://noshchartingsystem.com/Google9e.png)

Open up a text file, copy the entire contents of the file.

Open up a terminal where NOSH resides and enter the following commands:

`cd /noshdocuments/nosh-cs`
`sudo nano .google`

Paste the text in the file and save and change owners so it can be read by NOSH (mileage may vary depending on the Linux distribution you use).

`sudo chown www-data:www-data .google`
