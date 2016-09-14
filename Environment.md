# Setting up development environment #

This is a short guide on how to set up an environment for Audiveris' development. Although not required, we strongly recommend to use a good Java IDE that can be a great time saver. The two most popular IDEs for Java development - [Eclipse](http://www.eclipse.org) and [Netbeans](https://netbeans.org) - will be covered in this guide.

## Prerequisites ##

First of all, you'll need the following development tools installed and working:

+ [Java Development Kit (JDK) version 7 or later (version 8 is recommended)][1].
+ [Git](https://git-scm.com) version control system. It's the key part of each development package and will most likely be automatically installed with the development tools for your system. Otherwise, it's easy to find a Git package for your system elsewhere.
+ [Maven build tool][2] is required for compiling some Audiveris' dependencies from source.

## Setting up Audiveris' project in Netbeans IDE ##

+ you'll need to install the Gradle plugin in in Netbeans first. Go to **_Tools_** menu, choose the **_Plugins_** item, then select **_Available Plugins_**. Search for **_Gradle Support_**, check its box and hit the *Install* button.

+ clone or download Audiveris' source code to a directory of your choice.

+ get back to Netbeans, select **_File->Open Project_** and navigate to the directory you've just cloned the source code to. Netbeans should recognize a Gradle-based project there. Open it and everything should be set up automatically.

[1]: http://www.oracle.com/technetwork/java/javase/downloads/index.html
[2]: https://maven.apache.org