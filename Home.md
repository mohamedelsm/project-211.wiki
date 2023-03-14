# Project Description

The task of this project is to create a robot using LEGO EV3 kits that will deposit coloured cubes in their corresponding dropoff zones along a path. This wiki will serve to document the software design and other important aspects.

# Software System Overview
There will be 4 main software subsystems that will be designed and developed for the success of the robot. 

1. The first subsystem is the maneuvering subsystem, this subsystem is responsible for following the track and staying between the red and blue lines. It is also responsible for stopping when it reaches a drop-off zone along the path.

2. The second subsystem is the drop-off zone detection subsystem. Once the maneuvering subsystem has stopped at a point along the path with a drop-off zone, marked with a green stripe, this subsystem will search for the precise location of the drop-off zone relative to the position of the robot at the time. 

3. The third subsystem is the loading subsystem. This subsystem is in charge of getting the cube corresponding to the drop-off zone from the robot and loaded onto the dispense mechanism.

4. The forth subsystem is the delivery subsystem. Once the correct cube is loaded, this system will be deliver the cube from the robot onto the drop-off zone.

These subsystems activate sequentially and in a loop as shown in the figure below.

![alt text](https://github.com/mohamedelsm/project-211/blob/main/images/Software_Subsystems.jpeg)

## Maneuvering Subsystem

This is a flowchart describing the behaviour of the maneuvering subsystem. The robot starts by moving forward while constantly detecting the colour beneath it. If it detects red then it should turn right, and if it detects blue it should turn left, otherwise it should go forward then to stay to track. If it detects green then it means it has reached a drop-off zone and should stop and call the detection subsystem to start the delivery process.

![alt text](https://github.com/mohamedelsm/project-211/blob/main/images/Maneuvering.jpeg)

### Implementation

The subsystem was implemented using a series of if statement to evaluate which colour is being detected, then it would adjust the motors to do the required maneuvers. Throughout the multiple iterations of this code, the main variables that were at play were the ranges for the RGB values and the motor powers. 

- RGB ranges: In our early attempts, the robot would not detect the colours consistently enough which led to it leaving the track frequently. We used our results for the LAB2 as well as our own tests do adjust the RGB thresholds for each colours. They needed to be large enough to be able to detect under different lighting condition, but they also had to be distinct so the colours can be properly distinguished. From our tests, the following are the ranges we found to be acceptable for each colour:

| Colour      | R | G | B |
| :---        |    :----:   |  :----: | :----: |
| Red      | 160-190 | 10-28 | 10-16 |
| Orange   | 175-205 | 28-45 | 10-25 |
| Yellow   | 180-220 | 120-135 | 17-27 | 
| Green   | 20-45 | 60-75 | 15-25 | 
| Blue   | 15-30 | 15-30 | 25-40 | 
| Purple   | 100-140 | 8-20 | 20-35 | 

- Motor powers: We made multiple run with different motor powers to determine how sharp the robots turn should be. There were instances where the robot did not turn quickly enough and ended up leaving the track, so we opted for sharper turns to solve this issue.

Here is the current implementation (2023-03-14):
```python
   while True:
        rgb = COLOR_SENSOR.get_rgb()
        print(rgb)
        R=rgb[0]
        G=rgb[1]
        B=rgb[2]
        
        if R in range(110,190) and G in range(10,28) and B in range(10,16):
            print("red")
            MOTORL.set_power(-15)
            MOTORR.set_power(70)
        elif R in range(15,30) and G in range(15,30) and B in range(25,40):
            print("blue")
            MOTORL.set_power(70)
            MOTORR.set_power(-15)
        elif R in range(15,45) and G in range(40,75) and B in range(5,25):
            print("green")
            MOTORL.set_power(0)
            MOTORR.set_power(0)
        else:
            MOTORL.set_power(20)
            MOTORR.set_power(20)
        
        time.sleep(0.1)
```
