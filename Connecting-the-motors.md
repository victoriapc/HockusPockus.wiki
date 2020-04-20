Wire each motor to it's controller and each controller to the Raspberry Pi according to this plan :
![Motor controller wiring schematic](https://a.pololu-files.com/picture/0J10073.600.jpg?75d9ca5bb2e095e5c5f64350019e1b81)

Depending on the motor used, finding which wire corresponds to which coil might take a few tries. Using the motor's datasheet you should have indications helping you wiring it in the correct way.

Do not connect the logic power supply's ground to the motor power supply's.

The step pin, on the controller, signals the motor to move one step when receiving a rising edge. With our configuration, it was figured that 750 uS to 1 ms was the best period to use to get fast rotations with good torque. The slower your period, the higher the torque but the slower the motor and vice-versa.

The dir pin sets which direction the motor will rotate.

You might hear a small hum coming from your motor. You can add a capacitor (as shown on the schematic) to reduce power supply noise.

This motor controller heats up really fast if not wired correctly. Make sure to double check and to monitor the heat level. We managed to burn a breadboard while testing and do not recommend you doing so.