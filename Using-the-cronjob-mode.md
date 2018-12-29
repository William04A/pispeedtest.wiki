# Using the cronjob mode on PiSpeedtest:
### Please note: Cronjobs does not work right now because of a little mistake. This will be fixed in a few days with the next PiSpeedtest release.
The cronjob mode is an easy way to run one custom speedtest direct from your command line. Even though the name is called "cronjob mode", you can use it for lots of different tasks involving speedtesting.
Here are some potential use cases:
* You can use cron to run a command every hour to verify the internet connection of a device.
* You can put a script file on your desktop that you can quickly tap to process a speedtest.
* You can use cron to create an "ISP watchdog" that checks your internet connection and logs it every five minutes.

First things first: **cronjob statuses are located in the directory /cronjobs of PiSpeedtest!** There, you will find log files. Files are sorted by date.
**The cronjob mode does only support English at the moment. However, some output will be in the language set in the file "languageconfiguration.txt".**

To run a speedtest from a command prompt, simply move to de directory that PiSpeedtest is installed on:
`cd pispeedtest`
(assuming that you have installed PiSpeedtest on the path /pispeedtest)
Then, just execute the file "mainprogram.py" with the argument "-cronjob":
`python mainprogram.py -cronjob`
This will run both a network connection test and a speedtest. To run either of those, you can use these extra arguments:
* -speedtestonly - Run a speedtest only. No network connection verification test will be run.
* -networktestonly - Run a network test only. 

**Network tests verify that the device has an active connection to the router by sending a ping signal to it. The test does then send a ping signal to https://google.com to verify that the device is connected to the internet.** Performing a speedtest will basically verify everything a network test does (however, the code and approach are not the same), and it will also give you some internet connection values.
