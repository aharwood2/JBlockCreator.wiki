# Pre-built Binaries #
The tagged releases within the repository contain `*.jar` files which may be run directly. To access these, click on the `Releases` tab below the header on the repository main page `Code<>` tab. Locate and unzip the `JBlockCreator_vX.X_Binary.zip` archive then double-click the `*.jar` file to run the software.    
_Note: As images are not embedded, this file must be at the same directory level as the `images` directory for images to be accessible at run-time. This directory structure should be setup automatically when you unzip the archive._    

# Building from Source #
If you wish to build the latest development code from source, since v1.4 we provide Ant build files to enable you to do this. Clone the repository and checkout the `development` branch or simply download and unzip the source from the repository code page to begin.    
_Note: This guide assumes you are using a Windows machine; the build script provided is a Windows batch file. If you wish to use the software on another operating system, you will need to set the environment variables yourself and then call `ant run` to build and run the software._    

1. [Download Ant](https://ant.apache.org/bindownload.cgi)    
2. Unzip Ant to your chosen directory. **Remember the location of your Ant installation.**     
3. Download the [Java Development Kit and Java Runtime Environment](https://www.oracle.com/technetwork/java/javase/downloads/index.html). *We have tested this software using JDK 1.8u201 so you may wish to use the same version.* **Again remember the location of your JDK/JRE installations.**    
4. Locate the `JBlockCreator` source code and the `ant_build.bat` script. Edit the script and change the `ANT` and the `JAVA_HOME` definitions so they match the locations of your Ant and JDK installations respectively.
5. Locate the `build.properties` file and edit this file so the `jdk.home.1.8` definition matches the path to your JDK.
6. Save and close both files then double click the `ant_build.bat` file to build and run the application.