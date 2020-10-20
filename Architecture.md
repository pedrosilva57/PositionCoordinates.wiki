In this section, it will be presented the architecture of the proposed system. It starts with a description and characterization of the museum space, as well as a characterization of the movements to identify in Dead Reckoning, and the possible trajectories. It concludes with the final system architecture, describing the several modules.

# Description and characterization of the space
The IST’s Museum of Computing, located in the Taguspark campus, has a large collection of pieces, such as old computers, components, and network equipment, that display the history of computation. The room where it is located has several relevant characteristics that allow for the installation of specific sensors.

The floor is composed of several squares, which form a grid, such that the granularity of the position was defined as a square. This grid allows for an _x_ and _y_ coordinate system, being the axis represented by the inferior limit and the left limit of the room, respectively. This space was also equipped with BLE beacons, placed in strategic positions, which will be used for localization purposes.

Inside this room exits several tables, self-supporting machines, as well as some obstacles. There is only one entrance in use. Visitors are free to walk through the museum, with no predefined routes. Figure 2 illustrates the floor plan for the museum space used.

# Characterization of the movement
The precision of the navigation system is dependent on the knowledge and characterization of the human movement. For this analysis, an app was constructed so as to collect the sensor data and store it in files, which would be used to trace graphics.

## Step
It was known that when the user takes a step, there is a variation in some of the sensor’s output signals. This information allowed for further experiments to be conducted, collecting sensor data for walks, with multiple participants, of different ages, sex, and height. Based on the observations made from the resulting graphics, the step signature in the accelerometer’s _z_-axis 2, where the signal variation is larger, was identified. This signature is constituted by a maximum followed by a minimum, both of which must follow certain requirements. Figure 3 illustrates the shape of this signature.

Another important aspect of step detection is ratification, which is necessary to distinguish between an actual signature and a variation caused
by a random movement by the user. Two types of movement were analyzed: bow and stretching the arm. The signatures of these movements in the gyroscope's axis 3 were analyzed, to create a solution that reduces the possibilities of false positives during use.

## Turn
During some of the experiments for the step characterization, it was observed that when the user turned, there was a specific signature present in the output signal of some sensors, especially the gyroscope. To further analyze this situation, further experiments were made to characterize this signature, by collecting the sensor data of a user turning, after a small walk. The shape of the signature is constituted by a maximum if the user is turning left, or a minimum, if the user is turning right. Based on this, the thresholds for these values were defined, so as to implement a turn detector in this system. Figures 4 and 5 display the graphs with the turn signature in the _z_-axis of the gyroscope, for both the left and right turns, respectively.

## Trajectory characterization
In the museum space, visitors can move around freely in any direction they desire, with a few restrictions, namely going back. Figure 6 illustrates the possible forward directions. The user can go straight, turn left or right, or move diagonally to the sides.


