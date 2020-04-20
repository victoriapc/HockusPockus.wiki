# Welcome to the Hockus Pockus Wiki!
This Wiki contains all the information in order to build our project. It is divided in three sections: computer, mechanical and user interaction.

## Computer
The HockusPockus project uses a computer and a Raspberry Pi 3B+ in order to run the code. They both run ROS Melodic and are connected together by an Ethernet cable.

### Setting up the computer
The computer is the host of the ROSMASTER. It is in charge of the vision, the UI and the communication. The steps to set it up can be found here:

- [Setting Up the Computer](https://github.com/victoriapc/HockusPockus/wiki/Setting-up-the-computer)

### Setting up the Pi
The Pi is in charge of the motors. It receives the commands from a ROS topic. These steps allow you configure it.

- [Setting Up the Pi](https://github.com/victoriapc/HockusPockus/wiki/Setting-Up-the-Pi)

### Connecting the computer to the Pi
Once the Pi and the computer are setup, you need to connect them together in order to run ROS across multiple machines.

- [Connecting the computer to the Pi](https://github.com/victoriapc/HockusPockus/wiki/Connecting-the-computer-to-the-Pi)

## Mechanical
The *CADs* section contains all of the parts needed to build the project. It is divided in three folders: the table, the mecanism and game pieces. In the table folder, you can find the files for different configuration. Depending on the number of players, you can choose which center piece to use. For the mecanism, you'll also be able to access to all of the parts that need to be printed.

### Material needed
This page act as a BOM. It shows which parts are needed and how many. It includes all of the pieces, including the motors, the bearings and the belt used.

- [Material Needed](https://github.com/victoriapc/HockusPockus/wiki/Material-needed)

### Assembling the table and the mecanism
This section contains the steps to follow in order to assemble the different pieces of the table and the mecanism. It includes small videos that you can follow.

- [Assembling the table and the mecanism](https://github.com/victoriapc/HockusPockus/wiki/Assembling-the-table-and-the-mecanism)

## Electrical
Once the table is built, the two NEMA 17 stepper motors need to be connected to a power source and the A4988 drivers in order to communicate with the Pi. The following tutorial shows the steps required to achieve this.

- [Connecting the motors](https://github.com/victoriapc/HockusPockus/wiki/Connecting-the-motors)

## User Interaction
Once the computer and mechanical setup are completed, the user can finally launch the project and interact with the robot through the WebApp. 

### Launching the project
To acheive this, the code has to be launch on the computer and on the Pi:
- [Launching the project](https://github.com/victoriapc/HockusPockus/wiki/Launching-the-project)

### Configuring the vision algorithm
The vision algorithm can be reconfigured to get better performances. It can be acheived by following this tutorial.
- [Configuring the vision algorithm](https://github.com/victoriapc/HockusPockus/wiki/Configuring-the-vision-algorithm)
