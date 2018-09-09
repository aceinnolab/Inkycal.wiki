## Program used for starting the script at boot

The Installer uses a package named **supervisor** to start the main script at boot. 
Supervisor is a simple, yet powerful tool to managing and setting up programs at boot which cannot be started with crontab. 

Additionally, it doesn't try to start a script with brute force (constantly trying to start the script). It tries to start the program at boot and after a few failed attempts, stops doing so until the next boot.

After installing via `sudo apt-get install supervisor`, a .conf file needs to be created in `etc/supervisor/conf.d`. The Installer creates the file `E-Paper.conf`, with the following content:

* `[program:E-Paper]`
* `command = sudo /usr/bin/python3.5 /home/pi/E-Paper-Master/Calendar/stable.py`
* `stdout_logfile = /home/pi/E-Paper-Master/E-Paper.log`
* `stderr_logfile = /home/pi/E-Paper-Master/E-Paper-err.log`

In simple words, it starts the main script (stable.py) with python3.5, logs output in the file `E-Paper.log` inside the E-Paper-Master folder. Any errors are also logged in the file `E-Paper-err.log` in the same folder as the other log file.

To finally activate the program to run at boot, the following command is executed:
`sudo service supervisor start E-Paper`

If you wish to stop the service, use the following command:
`sudo service supervisor stop E-Paper`
