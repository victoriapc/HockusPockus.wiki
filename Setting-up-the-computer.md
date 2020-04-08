## Ubuntu 18.04
Ubuntu 18.04 is used in order to have access to ROS Melodic. Multiple step-by-step installation guides can be found online, but we recommand Ubuntu's guide, that can be found [here](https://ubuntu.com/tutorials/tutorial-install-ubuntu-desktop). You may need to create a bootable USB stick, using this [tutorial](https://ubuntu.com/tutorials/tutorial-create-a-usb-stick-on-windows).

Once the installation is complete, open a new terminal. You need to update your computer before doing the next steps.

    sudo apt update
    sudo apt install

## ROS

You need to install is ROS Melodic. Follow the steps provided on this page, downloading the **desktop-full** version.

- https://wiki.ros.org/melodic/Installation/Ubuntu

## WiringPi
WiringPi is installed in order to build all packages. However, the library is only used with the packages runned on the Pi. You can download it with the following commands:

    git clone https://github.com/WiringPi/WiringPi.git
    cd WiringPi/
    ./build

## HockusPockus
In order to use the code, you need to clone the source code in a catkin workspace, located in a directory named 'hockus' created below. You can achieve this with Git.
 
    sudo apt install git
    cd ~/
    mkdir -p hockus/src/
    cd hockus/src/
    git clone https://github.com/victoriapc/HockusPockus.git
    cd ..
    catkin_make



