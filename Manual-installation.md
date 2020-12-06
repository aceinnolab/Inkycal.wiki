# Manual installation

### Installing Inkycal
```bash
cd
git clone https://github.com/aceisace/Inkycal
cd Inkycal
pip3 install -e ./
```

### Creating file to run Inkycal
Open Terminal and run the following commands:
```bash
cd
nano inky_run.py
```
Paste the following content in the empty `inky_run.py` file:
```python
from inkycal import Inkycal # Import Inkycal

inky = Inkycal(render = True) # Initialise Inkycal
# If your settings.json file is not in /boot, use the full path: inky = Inkycal('path/to/settings.json', render=True)
inky.test()  # test if Inkycal can be run correctly, running this will show a bit of info for each module
inky.run()   # If there were no issues, you can run Inkycal nonstop
```

### Auto starting at boot
Run the following commands to enable startup at boot:
```bash
crontab -e
```
Choose `nano` if you are prompted to select an editor, then go to the last line of the file and add the following:
```bash
@reboot python3 /home/$USER/inky_run.py &
```

### Running local version of web-UI
coming soon...