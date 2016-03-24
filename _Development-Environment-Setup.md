### Adding and Installing a Development System
The following was written and tested on an Ubuntu 15.04 host.
##[Download Android Studio and SDK Tools](http://developer.android.com/sdk/index.html#Other)
The most likely choice is: All Android Studio Packages
## For this example, save in ~/source:
    mv ~/Download/android-studio-ide-135.1740770-linux.zip ~/source
    unzip android-studio-ide-135.1740770-linux.zip
    rm android-studio-ide-135.1740770-linux.zip

## Install Git and Gradle 1.4
    sudo apt-get install git gradle

## Install Java 1.8:
[Full instructions](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)

Or, just do:

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer
    java -version
        Expect: java version "1.8.0_..."

## Install 32 bit libraries...
    sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386 lib32z1

## Update .bashrc as required, e.g.:

    export ANDROID_HOME=~/Android/Sdk

    type -P studio.sh > /dev/null
    if [ $? -ne 0 ]; then
        PATH=~/source/android-studio/bin:$PATH
    fi

    type -P android > /dev/null
    if [ $? -ne 0 ]; then
        PATH=$ANDROID_HOME/tools:$PATH
    fi

    type -P adb > /dev/null
    if [ $? -ne 0 ]; then
        PATH=$ANDROID_HOME/platform-tools:$PATH
    fi

## Load the above:
    . ~/.bashrc

## Create the Android Studio Projects directory:
    mkdir ~/StudioProjects

## Start Android Studio
    studio.sh
    Choose not to import settings if this is a new installation
    Welcome: Next
    Install Type: Standard, Next
    Emulator Settings: Next
    License Agreement: Accept, Next
    Downloading Components: Finish (this will take a long time)

    Choose: Checkout project from Version Control
        Choose: Github
    Select the following repository:
        https://github.com/MythTV-Clients/MythtvPlayerForAndroid
    Press: Clone
        That completes the installation.

    Press: Yes (if you'd like to start working on the project now.)

    Click on the link: Install missing platform(s) and sync now

     Go to File > Settings > Plugins
        - Click on Browse repositories...
        - Search for Lombok Plugin
        - Click on Install plugin
        - Restart Android Studio

    Look at the line in the lower left and select Android
        This displays the LogCat window (which may have valuable
        debugging information.

    To check for an update from Github:
        Press the VCS down arrow

    To complile the project and download it to a device:
        Press the green right arrow icon (next to "presentation" roughly
        in the top center of the window.)
## Happy building!
