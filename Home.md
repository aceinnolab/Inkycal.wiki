# Frequently asked questions

### At a glance
---
* [Documentation](https://aceinnolab.github.io/Inkycal/)
* [Web-UI](https://aceinnolab.com/inkycal/ui)
* [Discord support server](https://discord.gg/sHYKeSM)
* [3D-printer files](https://github.com/aceinnolab/Inkycal/wiki/3D-printable-files)
* [Hall of fame](https://github.com/aceinnolab/Inkycal/wiki/hall-of-fame)

### Module-specific help:
* [Weather module (openweathermap)](https://github.com/aceinnolab/Inkycal/wiki/Openweathermap)
* [Agenda/Calendar](https://github.com/aceinnolab/Inkycal/wiki/Calendar-Agenda)

### Help! I installed Inkycal but my E-Paper is not showing anything
---
Sorry to hear that. You can get more detailed answers on Discord, but try the following first:
* Double check you have selected the correct e-paper model from the web-ui. If you are in doubt, double check the resolution of the E-Paper display
* Issue with wiring, e.g. Ribbon cables. Please double check if everything is connected properly. If in doubt, use Discord to ask for help.

### Debugging help
---
Inkycal logs events and errors on both the console and a log file.

Inkycal can be run manually with:
```bash
cd $HOME && source/venv/bin activate 
python3 inky_run.py
```
which will show logs and errors directly.

The log file can be found here:
```
Inkycal/logs/inkycal.log
```


### I found a bug or issue, what do I do?
---
If you are on Github, you can report the issue via the [ISSUES](https://github.com/aceisace/Inkycal/issues) button. Create a new Issue stating what went wrong and what you expected.

