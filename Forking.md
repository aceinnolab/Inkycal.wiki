# Regarding Forking
You are free to fork this repo and test out your own changes. If you do so, please add a backlink to the original repo as it's only natural to give credit to those who deserve. I also welcome all Pull-Requests and look forward to your changes/ improvements/ suggestions and comments as it makes the creator of the software happy to see what people can/ have accomplished.

**Refactoring:** If you want to refactor the Inky-Calendar software, you are free to do so. But please do note that I can't simply take over the changes or even use parts from your refactored software even if you tell me do so. The reason is that I simply won't be able to maintain the software if I do not do everything myself. The least I can do is to use your refactored software as a 'guideline' so some features can be implemented in the main branch. I hope you understand.

# Notes on Forking
## Installers and Installer-urls
The programm of the E-Paper Calendar software is installed through the single-line installer/s which are linked to the files 'Installer-with-debug' and 'Installer-without-debug' in the repo. If you are going to fork this repo and want to test changes __specific__ to your repo, don't forget to update the URLs of the installers in the README of your fork. For example, thr url of my installer is:
`https://github.com/aceisace/E-Paper-Calendar-with-iCal-sync-and-live-weather/blob/master/Installer-with-debug`

but on your fork, it might be:

`https://github.com/abcabc/E-Paper-Calendar-with-iCal-sync-and-live-weather/blob/master/Installer-with-debug`

Not changing the installer-urls will use the installers of the original repo.

## Do's and Dont's

* Do's:
1) If you have made (any significant) changes to your fork, please provide at least a short description of your changes. Something like: 'Added support for STM32 Controller' or 'Added Translation for Italian language' is enough. It's really complicated to know what has changed in your fork unless you provide a good and short description.

## Version of the Original Repo
Any fork is based on a version of the main repo. For example, your fork may be based on version 1.2 of the original repo. The 'Changelog.md' file or 'releases' icon give a more or less detailed explanation on the main changes which have been done since the last release. Please add a short description like 'based off on v1.3 of the original repo'.