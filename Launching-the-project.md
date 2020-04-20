Once the computer and the Pi are configured, and that the table and the mecanism are assembled, you'll be able to launch the project in order to use it. 

### Computer

Since the computer is hosting the ROSMASTER, it needs to be started first. This can be done by sourcing the terminal once the code successfully passed the *catkin_make* (which was done in a previous tutorial). The commands are the following:

    cd ~/hockus
    source devel/setup.bash

When its done, you can launch the computer, which will start the UI, the vision, the strategy and webcam.

     roslaunch main computer.launch

### Pi

Once the ROSMASTER is up, you can launch the packages running on the Pi. It's similar as the last step:

    cd ~/hockus
    source devel/setup.bash
    roslaunch main pi.launch

If you get an error saying that the ROSMASTER wasn't found, you may need to validate the IP address of your computer with the one set in the ROS_MASTER_URI. 

### Home page

On the computer, the UI should be open and you will be able to see the home page. If the video is not displayed, reload the page. From the home page, you can:

* Start a new game and choose the difficulty
* Control the robot manually by activating the joystick
* See the robot's position coordinate
* See the puck's position coordinate

You can also access other pages, like the webcam's configuration page or the settings. The next tutorial shows you how to configure the vision algorithm.