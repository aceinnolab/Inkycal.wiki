### Work in progress, please come back in a few days. Thanks in advance.

Should you require to completely uninstall the E-Paper Calendar software, please type in the following in the Terminal:

```
sudo apt-get remove --purge python3-pip python-rpi.gpio-dbgsym python3-rpi.gpio python-rpi.gpio python3-rpi.gpio-dbgsym python3-spidev git libopenjp2-7-dev libtiff5 && pip3 uninstall Pillow &&
sudo pip3 uninstall Pillow && sudo pip3 uninstall pyowm && sudo pip3 uninstall ics && pip3 uninstall pyowm && pip3 uninstall ics && sudo apt-get remove --purge supervisor -y && sudo apt-get clean && sudo apt-get autoremove -y && sudo sudo rm -r /home/pi/E-Paper-Master/
```

Then, reboot to apply changes. To reboot, you can enter this in the Terminal: `sudo reboot`