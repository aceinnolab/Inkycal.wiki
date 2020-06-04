# Manual installation
In case the installer doesn't work, please follow the instructions below to manually install the Inky-Calendar software:

* open the Terminal and run the following command:

`cd /home/"$USER" && git clone https://github.com/aceisace/Inky-Calendar`

This will take some time as it will download 120 megabytes of data.

* Install dependencies:

`cd /home/"$USER"/Inky-Calendar && pip3 install -r requirements.txt`

If you get some red lines (errors), please run: `pip3 install Pillow`

* Create symlinks (symbolic links) for the settings file and configuration file:

`ln -s /home/pi/Inky-Calendar/settings/settings.py /home/pi/Inky-Calendar/modules/`

`ln -s /home/pi/Inky-Calendar/settings/configuration.py /home/pi/Inky-Calendar/modules/`

* Add your settings

`cd /home/$USER/Inky-Calendar/settings`

open the settings-web-ui and enter your details. Click generate and follow the instructions at the bottom of the file.

* Run the new software 

`cd /home/$USER/Inky-Calendar/modules && python3 inkycal.py`