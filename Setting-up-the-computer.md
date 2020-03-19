## Ubuntu 18.04
Ubuntu 18.04 is used in order to have access to ROS Melodic. Multiple step-by-step installation guides can be found online, but we recommand Ubuntu's guide, that can be found [here](https://ubuntu.com/tutorials/tutorial-install-ubuntu-desktop). You may need to create a bootable USB stick, using this [tutorial](https://ubuntu.com/tutorials/tutorial-create-a-usb-stick-on-windows).

Once the installation is complete, open a new terminal. You need to update your computer before doing the next steps.

    sudo apt update
    sudo apt install

## ROS

The next thing you need to install is ROS Melodic. Follow the steps provided on this page:

- https://wiki.ros.org/melodic/Installation/Ubuntu

## Linux

To use ROS Melodic on a Raspberry Pi, you need to flash your microSD card with Ubuntu Mate 18.04. You can follow the tutorial below.

https://roboticsbackend.com/install-ubuntu-mate-18-04-on-raspberry-pi-3-b/

## External library installation


## HockusPockus source code
In order to use the code, you need to clone it in a catkin workspace, located in a directory named 'hockus' created below.

    cd ~/
    mkdir -p hockus/src/
    cd hockus/src/
    git clone https://github.com/victoriapc/HockusPockus.git
    cd ..
    rosdep install --from-paths src --ignore-src -r -y
    catkin_make



