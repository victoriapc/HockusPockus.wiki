## Ubuntu Mate
Ubuntu Mate's Raspberry Pi version is used in order to have access to ROS Melodic. Multiple step-by-step installation guides can be found online, but the main steps are:
1. Download Ubuntu Mate ([here](https://ubuntu-mate.org/raspberry-pi/))
2. Download a SD card flasher (ex. [Balena Etcher](https://balena.io/etcher/))
3. Flash the image on your SD card

Once your SD card is ready, you can boot your Pi. A screen, a keyboard and a mouse are needed to navigate in the Pi. Since your Pi is booting for the first time, you'll have to fill out a few information before accessing the desktop. You'll also be able to connect to Wifi.

From your desktop, open a new terminal. You can update your Pi with the following commands:

    sudo apt update
    sudo apt upgrade

A broken pipe error may occur. If it is the case, you can fix it with these commands (based on this [problem](https://askubuntu.com/questions/1062171/dpkg-deb-error-paste-subprocess-was-killed-by-signal-broken-pipe):
    
    sudo dpkg -i --force-overwrite /var/cache/apt/archives/nvidia-340_340.107-0ubuntu0~gpu18.04.1_amd64.deb
    sudo apt -f install

The problem should be solved and you will be able to upgrade your software.

## SSH
With SSH, the Pi will be accessible from your computer. For this section, you'll still need the screen, the keyboard and the mouse. 

Connect the Pi to the computer with an Ethernet cable. In your _Network Connections_, edit the wired connection. Under the *IPv4 Settings* tab, select **Shared to other computers** as the preferred method. Save the changes.

In a new terminal, you need to download OpenSSH Server, and start the service.
    
    sudo apt install openssh-server
    sudo systemctl enable ssh.service
    sudo systemctl start ssh.service
    sudo dpkg-reconfigure openssh-server

Your Pi should now be accessible from your computer. To access it, you need to find the IP adress of your Pi.

    hostname -I

From your computer, you can connect to your Pi with (your password will be needed):

    ssh name_of_your_pi@ip_adress

> name_of_your_pi: ex. hockus is the name in hockus@pockus

> ip_adress: found with hostname

You're now able to access to your Pi from your laptop. Follow this [tutorial](https://askubuntu.com/questions/1164074/how-to-connect-to-wifi-using-just-the-terminal) if you ever have problem connecting to Wifi.

## ROS
Directly on your Pi or by SSH, you need to install ROS Melodic. The steps to follow can be found [here](http://wiki.ros.org/melodic/Installation/Ubuntu). 

In the section 1.4, it is recommended to download the **desktop** version (not desktop-full). You may get errors in the step 1.5. A possible solution is to update and upgrade your Pi once again.

## wiringPi.h

The WiringPi allows us to send signals through the Raspberry Pi's pins. It is normally preinstalled in Raspbian, but we need to install it with Ubuntu Mate. In a new terminal, do the following commands:

    git clone https://github.com/WiringPi/WiringPi.git
    cd WiringPi/
    ./build

## Arduino.h

## Hockus Pockus
The final step is to download Hockus Pockus' source code. You need to install Git beforehand.
    
    sudo apt install git

Create your ROS workspace and build it.

    cd
    mkdir -p hockus/src
    cd hockus/src
    git clone https://github.com/victoriapc/HockusPockus.git
    cd ..
    catkin_make

Your Pi is fully setup!
