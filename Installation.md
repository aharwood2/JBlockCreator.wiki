# Pre-built Binaries #
The tagged releases within the repository contain `*.jar` files which may be run directly. To access these, click on the `Releases` tab below the header on the repository main page. Locate and unzip the `JBlockCreator_vX.X_Binary.zip` archive then double-click the `*.jar` file to run the software.    
_Note: As images are not embedded, this file must be at the same directory level as the `images` directory for images to be accessible at run-time. This directory structure should be setup automatically when you unzip the archive._    

# Building from Source #
If you wish to build the latest development code from source, since v1.4 we provide Ant build files to enable you to do this. Clone the repository and checkout the `development` branch to begin.    
_Note: This guide assumes you are using a Windows machine and the build script provided is a Windows batch file. If you wish to use the software on another operating system, you will have to call the Ant compilation commands yourself._    

1. [Download Ant](https://ant.apache.org/bindownload.cgi)    
2. Unzip Ant to the directory `C:\Ant`. (*Note that the build script assumes this is where your Ant installation is. If you want to put it somewhere different then be prepared to modify the* `ant_build.bat` *file to have it reference the correct path*.    
3. Download the [Java Development Kit and Java Runtime Environment](https://www.oracle.com/technetwork/java/javase/downloads/index.html). *We have tested this software using JDK 1.8u201 so you may wish to use the same version.*    
4. Double click the `ant_build.bat` file to build and run the application.    

**If your build fails and the software does not run then you may need to check the paths set in the** `ant_build.bat` **file to make sure they are the same on your system.**
