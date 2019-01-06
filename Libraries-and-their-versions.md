## Libraries
The E-Paper software uses some third-party libraries from other developers on Github. First of all, they also deserve credit as they have spent a lot of time and effort for creating easy-to-use and up-to-date libraries with lots of documentation and support. That's why I'd like to personally thank Claudio Sparpaglione for pyowm, Alex Clark and Contributors for Pillow and lastly Nikita Marchant for ics.py.

By default, the Installer installs the latest (stable) version from each library. As there have been issues with some of the latest versions in some libraries, the Installer specifies which version to use for some libraries. Please do note that some libraries will/have dropped support for Python2. Due to this, the installer will install all libraries only for Python3. If you wish to test your own code with those libraries, please use Python3.

Below is a list containing 3rd party libraries fro the E-Paper software and their versions:
* Pillow (forked form PIL - Python Imaging Library)            --> v.5.3.0
* pyowm (Python openweathermap library)                        --> v.2.10
* ics (python ics/ iCal parser)                                --> v.0.4