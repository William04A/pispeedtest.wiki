Welcome to the PiSpeedtest Quickstart Guide!
This guide contains all the info you need to set up PiSpeedtest on your computer.
**_While PiSpeedtest works on almost all platforms, this tutorial is based on a Windows setup. However, it is similar to other platforms._**
## Step 1: Ensure that you have downloaded Python 3:
Python can be downloaded from [here](python.org).
After downloading, run the setup program. Choose "Custom setup" and make sure to select all options where you choose installation alternatives (like this:)
<br>
![](https://image.ibb.co/dhy9bK/optional.png)
![](https://image.ibb.co/gBPt3z/advanced.png)
This is just to ensure compatibility with as many devices as possible.
When the installation is complete, open the terminal on your computer. As this tutorial is based on the Windows setup, you can hit the Windows and R key at the same time an type "cmd". Now, type "python" just to ensure that the Python command line interface works and is up-to-date. If it says like this:
![](https://image.ibb.co/fq93GU/Screenshot_429.png)
you are good to go. Type exit() and hit enter to get back to the CMD interface. What you just opened was the Python Interface.
Type "python -m pip install --upgrade pip" to get the latest version of pip, which will install the required packages for PiSpeedtest.

## Step 2: Install git
Download git from here: https://git-scm.com/downloads. Follow the steps in the instruction and you could be done.
Verify that git is working by opening a terminal window (cmd on Windows, for example) and typing "git", If you see some relevant text, you have git installed.

## Clone the PiSpeedtest repository:
You can now get started with cloning the PiSpeedtest application. Create a new folder and move into it using "cd" commands. Here is how to do that if you don´t know: https://www.git-tower.com/learn/git/ebook/en/command-line/appendix/command-line-101 (see "Finding Your Way Around). 
Now, type `git clone https://github.com/William04A/pispeedtest.git`. You should see the text "Cloning into PiSpeedtest" appearing and it usually takes less than a minute to complete. Now, you can open the folder you installed PiSpeedtest in and start to install PiSpeedtest.

## Install PiSpeedtest:
Now, you are good to go! You can run the file "automaticsetup.py" and then wait for it to complete, but if it rapidly closes, you should verify that all the requirements are installed by going back to the cmd window (or starting a new one) and typing the following commands (one by one):
Press enter after each command and let it finish until you enter the next command.
* pip install speedtest-cli
* pip install beautifulsoup
* pip install Pillow
* pip install requests
The "pip install requests" command only needs to be executed on some computers that don´t have the "requests" library pre-installed with Python.

**Welcome to PiSpeedtest and an awesome way to process and run multiple speedtests on your computer!**