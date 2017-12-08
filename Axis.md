In our pyswervedrive library, we use a right-handed coordinate system, with the x-axis facing forward out the robot, the y axis out the left, and the z-axis pointing upwards, as shown in the image below.

<a href="url"><img src="https://i.stack.imgur.com/0hxY1.png" align="center" height="140" width="140" ></a><br />

Curling your fingers from the x to the y-axis in a right-handed system such as this gives you a positive rotation about the z-axis (which should give you a :arrows_counterclockwise: counterclockwise rotation about the z-axis)

We describe our velocity state or command using a 3 numbers - vx, vy, and vz. In the context of our swerve software, vx and vy are the linear velocities along the x and y axis in m/s, whereas *vz is angular velocity in radians/s* about the z axiss (as there, at least yet, is no need for us to specify an up/down linear velocity with vz - flying game confirmed? ;P).