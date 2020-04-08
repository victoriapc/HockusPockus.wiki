## SSH
Connect the Pi to the computer with an Ethernet cable. On the Pi, edit the Wired connection, which can be found in the _Network Connections_ menu. Under the *IPv4 Settings* tab, select **Shared to other computers** as the preferred method. Save the changes.

Once it's done, the computer should now be connected to the Pi a *Connection established* message should appear. The Pi's IP address is automatically set to 10.42.0.1. From your computer, you can connect to your Pi with (your password will be needed):

    ssh name_of_your_pi@10.42.0.1

> name_of_your_pi: ex. hockus is the name in hockus@pockus

You're now able to access to your Pi from your laptop. Follow this [tutorial](https://askubuntu.com/questions/1164074/how-to-connect-to-wifi-using-just-the-terminal) if you ever have problem connecting to Wifi. 

## ROS Terminal Setup

The ROSMASTER is hosted on the computer. While connecting to the Pi, the computer was given a specific IP address. On the computer, open a terminal and run this command:

    ifconfig

This will show all of the connections. The ethernet connection should start with an *e* (for example, eth0). Find the address that looks like *10.42.0.X*, where X is a number specifically assigned to your computer. This address is important for the following steps.

In a terminal on your computer, do the following commands, replacing X with the number found in the last step:

    echo export ROS_MASTER_URI='http://10.42.0.X:11311' >> ~/.bashrc
    echo export ROS_IP=10.42.0.X >> ~/.bashrc

On the Pi, do these commands in a terminal as well (don't forget to change X once again):

    echo export ROS_MASTER_URI='http://10.42.0.X:11311' >> ~/.bashrc
    echo export ROS_IP=10.42.0.1 >> ~/.bashrc

These commands will allow ROS to communicate with multiple machines each time a new terminal is open, which allows you to save a lot of time.