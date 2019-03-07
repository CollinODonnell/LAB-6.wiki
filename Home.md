Lab 6- Simple Robot Sensing and Movement

By: Katelyn Rice, Chrissy Witt and Collin O'Donnell

**Summary:** The purpose of this lab was to experimentally become more familiar with coding in arduino as well as problem solving while using the robots previously built to execute simple arduino codes. Throughout this lab, sample codes that were either given in the lab manual or found on arduinos website, were combined with newly introduced topics in order to have the robot follow commands specifically regarding performing line sensing tasks.  This lab required us to follow a set of given tasks comprised of simple steps that led up to a larger combined task, which will be carried over for use in the next lab. In summary, this lab was constructed in order to allow us to become familiarized with the capabilities of arduino in a real life aspect. 

**Materials** 

Robot

Computer

MicroUSB cord

Arduino

Electrical tape on ground

**Assembly Procedures**

Step 1.) Gather all materials needed for lab 

Step 2.)  Power on robot


**Test Equipment**

Same as Materials

**Test Procedures** 

Step 1.)Use the multimeter to measure the output of the light sensors while being subjected to ambient light

Step 2.) Repeat measuring the output of the light sensors when subjected to flashlight as well as being covered

Step 3.) Repeat measuring the light sensor output using a multimeter while the robot is over top of the electrical black tape on the ground as well as the white tiles. Record the values

Step 4.) Create a program that reads the two previously mentioned sensor valued and displays them in separate columns on a serial monitor

Step 5.) Assign the code to read the value as an “X” when over the tape and an “O” when over the tile

Step 6.) Use Arduino codes to program the robot to move forward at three different speeds

Step 7.)Use Arduino codes to program the robot to go forward 10 feet, document the time taken

Step 8.) Use Arduino code to program the robot to travel 10 feet forward then 10 feet back

Step 9.) Finally, use Arduino codes to program the robot to drive straight for 5 feet and then stop when it senses the black electrical tape



**Test Results**

No data collected, functionality. Arduino codes approved by Robby in person.


**Lab Questions**

This first code was the beginning stage and making sure we got a reading for each sensor. We need to convert the sensors onto a 5V interval, that is why we do 5.0/1024.0.

<img width="450" alt="screen shot 2019-02-27 at 2 48 17 pm" src="https://user-images.githubusercontent.com/46762563/53926118-4de62300-4050-11e9-89ab-98bfdc622a8f.png">

The 2nd code is still reading like the first code, but this time printing an "O" or "X" depending on if the sensor reading is above or below our threshold. Which is based on whether the robot is over the tape or the tile. 

<img width="401" alt="screen shot 2019-02-27 at 3 07 20 pm" src="https://user-images.githubusercontent.com/46762563/53926148-63f3e380-4050-11e9-9209-b190124400e9.png">

This code is having our robot move at a very low speed, where it took us 31.6 seconds to reach our distance mark. We had to figure out which marks had to be HIGH and LOW based on how our robot functioned, once we figured that out, our wheels spun the right way.

<img width="327" alt="screen shot 2019-02-27 at 3 25 48 pm" src="https://user-images.githubusercontent.com/46762563/53926169-75d58680-4050-11e9-9ffe-bf0e521415fa.png">

This code is the same as the last besides the numbers in PWMA and PWMB. This just makes the wheels turn faster, i.e. make the robot quicker. The robot covered our target distance in 12.5 seconds this time. Much faster than the slow speed. 

<img width="324" alt="screen shot 2019-02-27 at 3 27 08 pm" src="https://user-images.githubusercontent.com/46762563/53926217-a4536180-4050-11e9-92e9-041c4154a9d9.png">

This code is the same as the last besides the numbers in PWMA and PWMB. The robot covered our target distance in 5.5 seconds this time. Even faster than the medium speed. We also have the numbers at different values because our robot liked to drift one way, we compensated for this by increasing the one wheel speed to make it go straight. 

<img width="332" alt="screen shot 2019-02-27 at 3 29 47 pm" src="https://user-images.githubusercontent.com/46762563/53926236-b59c6e00-4050-11e9-8d6c-97d33cfa73f2.png">

This code makes the robot go straight for 2.5 seconds, then turn for 1.5 seconds and repeat. This will make the robot go in a square.

<img width="336" alt="screen shot 2019-02-27 at 3 52 40 pm" src="https://user-images.githubusercontent.com/46762563/53926306-001dea80-4051-11e9-8216-2e2e4778c4e5.png">

This code had the robot go a medium speed straight for 10 feet then backwards for 10 feet. We do this by changing the code for the tire direction for the backwards direction.

<img width="394" alt="screen shot 2019-02-27 at 3 56 00 pm" src="https://user-images.githubusercontent.com/46762563/53926331-1166f700-4051-11e9-8711-3999ba078074.png">

This final code had the robot run straight at a normal speed, once the light sensor reached below our threshold, i.e. reach the black tape, the robot would stop moving. We have extra code in here printing "O" and "X" values but that is extra information that isn't needed.

<img width="400" alt="screen shot 2019-02-27 at 4 14 20 pm" src="https://user-images.githubusercontent.com/46762563/53926354-25125d80-4051-11e9-8cb8-ee94fb08d223.png">

**Discussion**
During this lab, our group got the chance to experiment with our robot. This is the first time we have actually gotten to write a significant amount of code in arduino and we used trial and error until we could problem solve and get our code to run properly, such as changing the delay or velocities. We continuously ran tests on the robot, determining the range of values that would print when the sensors were over the tile versus over the black tape. The cutoff between the two was generally around 4.20 V. We also discovered that the minimum output that caused the robot to move forward was around 60. Throughout the lab, our group had fun refreshing our programming skills and brainstorming to determine the most efficient way to code our robot to perform the tasks we were assigned. 





