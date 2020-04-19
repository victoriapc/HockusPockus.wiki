# Calibration of the vision algorithm #
The detection of the puck is configurable. This is useful if you change the color of the puck. You can also use this if the ambient lighting changes so much that the robot starts to perform badly. Below, you'll find a video that shows the steps to calibrate your camera. If you need additional information, the steps are detailed underneath the video. 

# Video
You can click on the following gif to be redirected to the youtube video (where it will be bigger and clearer) : 

[![Watch the video](ressources/visionConfig/visionConfiguration.gif)](https://youtu.be/6wMHPjKQHN4)

# Additional explanations 

## Starting the reconfiguration process
First, click on the webcam icon of the sidebar
![alt](ressources/visionConfig/sideBarStart.png)

Then, click on the start button
![alt](ressources/visionConfig/startButton.png)

## Configuration of the limits of the robot
Then, you need to define the play area of the robot. To do so, enter the width and height that the robot can reach (the default values are good if you followed our instructions when you built the mecanism, but you can change them if you made it bigger or smaller). These values are in meters. Then, make sure that the robot is positionned at the top left corner of the screen. This will correspond to its home position and its lower position limits. Click on the center of the robot. It will then move to the bottom right corner of the screen. Click on its center again. This corresponds to its upper position limits. The robot will return to its home position.
![alt](ressources/visionConfig/firstClick.png)

It will then move to the bottom right corner of the screen. Wait for it to reach its destination and click on its center again. This corresponds to its upper position limits. The robot will return to its home position.
![alt](ressources/visionConfig/secondClick.png)

## Adjusting the radius
When you will launch the calibration process, the puck will most likely not be in the center of the screen. Place the puck at the center of the red calibration circle.
![alt](ressources/visionConfig/beginAdjustRadius.png)

The red calibration circle must have the same size as the puck. Use the slider to adjust the radius.
![alt](ressources/visionConfig/endAdjustRadius.png)

## Adjusting the HSV values
The program will first try to find the best [HSV](https://en.wikipedia.org/wiki/HSL_and_HSV#Basic_principle) values. After the autoconfiguration process is over, the puck should be clearly visible, but noise might also be present (i.e, there may be other elements that standout as well (the noise is circled in red on the provided picture)). The [HSV](https://en.wikipedia.org/wiki/HSL_and_HSV#Basic_principle) sliders can be used to remove the noise. If after changing their values you eventually can't see the puck anymore, you can press the "Reset" button to reapply the values that were calculated by the autoconfiguration process. 
![alt](ressources/visionConfig/HSVwithNoise.png)

## Ending the configuration process
When you are satisfied with the result, press the "Apply" button.
![alt](ressources/visionConfig/HSVOk.png)

## Ready to play ! 
![alt](ressources/visionConfig/Done.png)
If the calibration process was successful, the display should circle the puck as you move it around.
