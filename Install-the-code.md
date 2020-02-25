## Linux

To use ROS Melodic on a Raspberry Pi, you need to flash your microSD card with Ubuntu Mate 18.04. You can follow the tutorial below.

https://roboticsbackend.com/install-ubuntu-mate-18-04-on-raspberry-pi-3-b/

## ROS

ROS Melodic Morenia for Ubuntu 18.04 was used in this project. 

The following steps can be use to install it :

http://wiki.ros.org/melodic

## External library installation


## Code installation

The first thing that needs to be done is to make sure Ubuntu is up to date and ready to be use.

    sudo apt update
    sudo apt upgrade

This command will install the required general libraries for the project to run.
If this step fails install them separately following the recommanded missing library.

    sudo apt install nodejs-dev node-gyp libssl1.0-dev ros-melodic-rosbridge-server ros-melodic-web-video-server

The web interface uses http-server. You need to install npm beforehand in order to use it.

    sudo apt install npm
    sudo npm install http-server -g

In order to use the code, you need to clone it in a catkin workspace, located in a directory named 'hockus' created below.

    cd ~/
    mkdir -p hockus/src/
    cd hockus/src/
    git clone https://github.com/victoriapc/HockusPockus.git
    cd ..
    rosdep install --from-paths src --ignore-src -r -y
    catkin_make

Once you have access to the code, you need to allow the script to work

    cd ~/hockus/src/HockusPockus/ui/src/
    chmod 755 ui.sh

Configure your webcam by finding its path. Currently, the used path is /dev/video0, which will mostly be your case if you don't have another camera or webcam connected to your computer.

If it's not the case, change the path in the webcam's launch file.

You are now ready to launch the interface from the hockus folder.

    cd ~/hockus/
    source devel/setup.bash
    roslaunch main main.launch

