NOSH is best installed on a Linux system, for security, speed, cost, and reliability.  You can attempt to install NOSH on a Mac or Windows system, but the following instructions are based on a Linux system.  For novice users, it is recommended that you install the [Ubuntu Desktop operating system](http://www.ubuntu.com/download/desktop) for ease of installation and use.  Furthermore, with Ubuntu, you get to install NOSH the easy way without worrying what other packages and applications you need to have before NOSH can be installed.


There are 2 ways you can install NOSH ChartingSystem.

[Ubuntu PPA Method](https://github.com/shihjay2/nosh-cs/wiki/Installation#ubuntu-ppa)<br>
[Manual Method](https://github.com/shihjay2/nosh-cs/wiki/Installation#manual-method)

### Ubuntu PPA

If you have Ubuntu installed (Ubuntu Desktop, not Ubuntu Server, is recommended for novice users), add this PPA to your repository in the following manner.
If you’re using the most recent version of Ubuntu (or any version from Ubuntu 9.10 onwards), you can add a PPA to your system with a single line in your terminal.

**Step 1:** Open a terminal and enter:
<code>sudo add-apt-repository ppa:shihjay2/nosh-chartingsystem</code>
Your system will now fetch the PPA’s key. This enables your Ubuntu system to verify that the packages in the PPA have not been interfered with since they were built.

**Step 2:** Make sure you have Main, Universe, Restricted, and Multiverse repositories enabled under Software & Updates when you click on the Ubuntu logo (upper left hand corner).

**Step 3:** Now, as a one-off, you should tell your system to pull down the latest list of software from each archive it knows about, including the PPA you just added:
<code>sudo apt-get update</code>

**Step 4:** Now you’re ready to start installing software from the PPA!
<code>sudo apt-get install nosh-cs</code>

[Learn more about Personal Package Archives here.](https://help.launchpad.net/Packaging/PPA)

Now, go to [post-installation procedures](https://github.com/shihjay2/nosh-cs/wiki/Post-Installation-Procedures).

### Manual method

**Step1:** Make sure you have all the [prequisites installed and running on your system](https://github.com/shihjay2/nosh-cs/wiki/Prerequisites).

**Step 2:** [Download the latest file from GitHub](https://github.com/shihjay2/nosh-cs/archive/master.zip).

**Step 3:** Unzip the file to a directory of your choice.  Read the README.linux file to determine if you meet all the prerequisites prior to installation.

**Step 4:** Go to the “nosh-cs” directory that was just created and type,
<code>sh install.sh</code>

Now, go to [post-installation procedures](https://github.com/shihjay2/nosh-cs/wiki/Post-Installation-Procedures). 