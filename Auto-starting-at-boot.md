
```
# install package for auto-start of Inky-Calendar at boot
sudo apt-get install supervisor -y
# create supervisor configuration file:
sudo mousepad /etc/supervisor/conf.d/inkycal.conf
#[program:Inky-Calendar]
[program:Inky-Calendar]
command = /usr/bin/python3 /home/pi/Inky-Calendar/modules/inkycal.py

stdout_logfile = /home/pi/Inky-Calendar/logs/logfile.log
stdout_logfile_maxbytes = 5MB
stderr_logfile = /home/pi/Inky-Calendar/logs/errors.log
stderr_logfile_maxbytes = 5MB

# activate startup at boot
sudo service supervisor start Inky-Calendar
#stop with
#sudo service supervisor stop Inky-Calendar
#check status with
#sudo service supervisor status Inky-Calendar
```