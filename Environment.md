# Setting up development environment #

This is a short guide on how to set up an environment for Audiveris' development. Although not required, we strongly recommend to use a good Java IDE that can be a great time saver. The two most popular IDEs for Java development - [Eclipse](http://www.eclipse.org) and [Netbeans](https://netbeans.org) - will be covered in this guide.

## Prerequisites ##

First of all, you'll need the following development tools installed and working:

+ [Java Development Kit (JDK) version 7 or later (version 8 is recommended)][1].
+ [Git](https://git-scm.com) version control system. It's the key part of each development package and will most likely be automatically installed with the development tools for your system. Otherwise, it's easy to find a Git package for your system elsewhere.
+ [Maven build tool][2] is required for compiling some Audiveris' dependencies from source.

Besides the above mentioned tools you'll need to have Tesseract language files for
[Tesseract OCR][3] to work properly. Please keep in mind that Tesseract is mandatory
for both building and running Audiveris. __It's currently not possible to use
Audiveris without Tesseract.__

You'll need at least the english language data. Other required languages can be
installed, too. Please check [this guide][4] for further details.

## Setting up Audiveris development in Netbeans IDE ##

+ you'll need to install the Gradle plugin in Netbeans first. Go to **_Tools_** menu, choose the **_Plugins_** item, then select **_Available Plugins_**. Search for **_Gradle Support_**, check its box and hit the *Install* button.

+ clone or download Audiveris' source code to a directory of your choice.

+ get back to Netbeans, select **_File->Open Project_** and navigate to the directory you've just cloned the source code to. Netbeans should recognize a Gradle-based project there. Open it and everything should be set up automatically.

## Setting up Audiveris development in Eclipse IDE ##

The latest version of Eclipse already includes Gradle support via Gradle's official
Buildship plugin. As opposite to Netbeans, Eclipse doesn't automatically recognize
Gradle projects during file opening. You need to import Gradle projects explicitely.

In Eclipse Neon, go to **_File->Import..._**, select **_Gradle Project_** from
**_Gradle_** folder and click the **_Next_** button.

Navigate to the root directory of the Audiveris project and click **_Finish._**

Importing the project will take a while because dependencies need to be downloaded
first. After Eclipse has completed the import process, you can navigate through
the sources in the Project Explorer (select **_Window->Show View->Project Explorer_**)
or run project's tasks in **_Gradle tasks._**

[1]: http://www.oracle.com/technetwork/java/javase/downloads/index.html
[2]: https://maven.apache.org
[3]: https://github.com/tesseract-ocr/tesseract
[4]: https://github.com/tesseract-ocr/tesseract/wiki