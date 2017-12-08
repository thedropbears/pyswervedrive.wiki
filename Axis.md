In our pyswervedrive library, we use a right-handed coordinate system, with the x-axis facing forward out the robot.

![](https://i.stack.imgur.com/0hxY1.png)

We describe our angular velocity (or angular velocity command) using a vector of 3 numbers - vx, vy, and vz. In this context, vx and vy are the linear velocities along the x and y axis in m/s, whereas *vz is angular velocity in radians/s* (as there, at least yet, is no need for us to specify an up/down linear velocity with vz - flying game confirmed? ;P).