**info**: All of the steps below are done automatically by the single-line installer. If the script doesn't start automatically at boot, in 99% of all cases, it comes down to 2 things; 
1) Incorrect or missing openweathermap api key, city name, country name or incorrect ical url.
2) No network connection. The script needs to communicate with the servers to fetch data.

## Program used for starting the script at boot
The Installer uses a package named **supervisor** to start the main script at boot. 
Supervisor is a simple, yet powerful tool to managing and setting up programs at boot which cannot be started with crontab. It can also help debug issues by logging errors and output.

What's more, it doesn't try to start a script with brute force (constantly trying to start the script). It tries to start the program at boot and after a few failed attempts, stops doing so until the next boot.

After installing via `sudo apt-get install supervisor`, a .conf file needs to be created in `etc/supervisor/conf.d`. The Installer creates the file `E-Paper.conf`, with the following content:

* `[program:E-Paper]`
* `command = sudo /usr/bin/python3.5 /home/pi/E-Paper-Master/Calendar/E-Paper.py`
* `stdout_logfile = /home/pi/E-Paper-Master/E-Paper.log`
* `stdout_logfile_maxbytes = 1MB`
* `stderr_logfile = /home/pi/E-Paper-Master/E-Paper-err.log`
* `stderr_logfile_maxbytes = 1MB`

In simple words, it starts the main script (stable.py) with python3.5, logs output in the file `E-Paper.log` inside the E-Paper-Master folder. Any errors are also logged in the file `E-Paper-err.log` in the same folder as the other log file.

To finally activate the program to run at boot, the following command is executed:
`sudo service supervisor start E-Paper`

If you wish to stop the service, use the following command:
`sudo service supervisor stop E-Paper`
