## Configuration Options

The following are what should be provided in the various fields in the `SwerveModuleConfig` `namedtuple`, used to specify module configuration (to be used as [specified here](https://github.com/thedropbears/pyswervedrive/wiki/Using-the-Library)):

`steer_talon_id` - CAN Bus ID of the Talon SRX to be used for steering.

`drive_talon_id` - CAN Bus ID of the Talon SRX to be used for driving.

`steer_enc_offset` - Steer encoder offset, in native encoder units (position reported by the Talon SRX when in the zero position - with the motor side of the module pointing forward on the robot. MUST be wrapped to between 0 and 1 - range of 1 module revolution in native encoder units)

`reverse_steer_direction` - Boolean specifying whether to reverse the direction of the steer motor on the swerve module.

`reverse_steer_encoder` - Boolean specifying whether to reverse the direction of the steer encoder relative to the direction of the command given to the steer motor (to be used if the feedback is going in the wrong direction).

`reverse_drive_direction` - Boolean specifying whether to reverse the direction of the drive motor on the swerve module.

`reverse_drive_encoder` - Boolean specifying whether to reverse the direction of the drive encoder relative to the direction of the command given to the drive motor (to be used if the feedback is going in the wrong direction).

`drive_enc_gear_reduction` - Gear reduction from the drive encoder to the drive output shaft.

`wheel_diameter_meters` - Wheel diameter in meters 

`drive_motor_free_speed` - Free speed of the wheel (i.e. what does the SRX report as the velocity in open loop mode when 12V supplied - used to calculate feedforward term)

`x_pos` - [x-position](https://github.com/thedropbears/pyswervedrive/wiki/Axis) of the module relative to the center of the robot, in meters.

`y_pos` - [y-position](https://github.com/thedropbears/pyswervedrive/wiki/Axis) of the module relative to the center of the robot, in meters.