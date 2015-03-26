### Adding and Installing a Development System
The following was written and tested on an Ubuntu 14.04
host.
## Download Android Studio:
    http://developer.android.com/sdk/index.html#Other
## Then:
    sudo mv ~Download/android-studio-ide-135.1740770-linux.zip /srv
    sudo chown yourUser:yourGroup /srv
    sudo unzip android-studio-ide-135.1740770-linux.zip
    sudo rm android-studio-ide-135.1740770-linux.zip

## Install Git and Gradle 1.4
    sudo apt-get install git gradle

## Install Java 1.8:
    Full instructions here:
    http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html

    Or, just do:
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer
    java -version
    Expect: java version "1.8.0_40"

## Update .bashrc as required, e.g.:

    export ANDROID_HOME=/home/yourUserNAme/android/Sdk

    type -P studio.sh > /dev/null
    if [ $? -ne 0 ]; then
        PATH=/srv/android-studio/bin:$PATH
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
    cd ; . ./.bashrc

## Create the Android studioProjects directory:
    mkdir Android\ studioProjects

## Start Android Studio
    studio.sh
    Choose not to import settings if this is a new installation
    Welcome: Next
    Install Type: Standard
    Emulator Settings: Next
    License Agreement: Accept/Next
    Downloading Components: Finish

    You may need to follow the link if 32 bit libraries are required.
    Just do it in another window and click on the Retry button:
    sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386 lib32z1

    Choose: Checkout project from Version Control
    Paste the following in Vcs Repository URL:
        https://github.com/MythTV-Clients/MythtvPlayerForAndroid
    Press: Clone
    Press: Yes (if you'd like to start working on the project now.)
    Click on the link: Install missing platform(s) and sync now
    Hover over the box in the lower left, select: Android
        This displays the LogCat window (which may have valuable
        debugging information.

    Want to check for an update from Github?
        Press the VCS down arrow
    Want to complile the project and download it to a device?
        Look for the project, e.g. mobile in the center and
        then press the green right arrow icon next to it.
## That's it!