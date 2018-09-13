For Windows systems an installer is provided that uses the NSIS installer system.
## what you need
The simplest way to get NSIS is to download the **HM NIS EDIT** from here:
[http://hmne.sourceforge.net](http://hmne.sourceforge.net).

Additionally you need the NSIS compiler that can be found here:
https://sourceforge.net/projects/nsis/ 

After installation you can load the provided NSI-file from the Audiveris GIT repro (under path /dev):
_**Installer.nsi**_

## Setup the Installer IDE
You need to create/modify the Compiler profile (you can simply use the default) in order to provide the version number for the creation of the setup file:

**NSIS | edit compiler profile**
opens the list of profiles. Select "**default**" and press "**edit profile**".
In the following dialog window press "Add" in order to create a new compiler directive "VERSION", with the version ID as value.

## Prerequisites
### Binaries
The installer expects the Audiveris binaries in the directory /build/distributions/Audiveris. During compilation using gradlew only a zipped file is created. It must be unpacked before running the NSIS compiler.
Assure to have a clean build! To be sure you can run "./gradlew clean build" before building the code.


### Tesseract
The tesseract data are expected in exact this directory of your PC:
**C:\Program Files (x86)\tesseract-ocr\tessdata**

If they are at a different place, you need to edit the NSI file.

## Compilation
Finally you should be able to start the compilation process by "NSIS | compile script".
The compiled setup file will be in the same directory as the NSI file (normally: /dev)




