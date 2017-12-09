This package is for use with robotpy & magicbot, and is to be cloned/submodule'd/subtree'd/etc. into the same directory as your robot.py.

To create SwerveModule instances, you need to tell magicbot to create a module and specify a configuration. This can be done like so:


```
from pyswervedrive.swervemodule import SwerveModule, SwerveModuleConfig

class Robot(magicbot.MagicRobot):

    module_a = SwerveModule
    module_a_cfg = SwerveModuleConfig(
        steer_talon_id=8, drive_talon_id=1, steer_enc_offset=0.261,
        reverse_steer_direction=True, reverse_steer_encoder=True,
        reverse_drive_direction=False, reverse_drive_encoder=False,
        drive_enc_gear_reduction=5.43956, wheel_diameter_meters=2.54 * 3,
        drive_motor_free_speed=700,
        x_pos=0.3, y_pos=0.3)
    module_b = SwerveModule
    module_b_cfg = SwerveModuleConfig(
    ...
```

If you want to use the SwerveChassis with it, you will need to create a magic instance of the SwerveChassis, and also make an injectable list of the modules we you want to use as a member of your Robot class. This should be *after* the module objects get initialized by magicbot, so you need to put the code to create the list in ```createObjects```.

```
from pyswervedrive.swervechassis import SwerveChassis

class Robot(magicbot.MagicRobot):
    # Magic module creation/config here

    # Swerve chassis
    chassis = SwerveChassis
 
    def createObjects(self):
        # List of modules to be injected into SwerveChassis.
        # **MUST** be self.modules
        self.modules = [self.module_a, ... ]
```

The `swerve` branch of [our magicbase repository](https://github.com/thedropbears/magicbase/tree/swerve) is configured to work out of the box with pyswervedrive (only requires cloning pyswervedrive into it, and the code should be ready to deploy). So all you need to do is checkout the `swerve` branch of magicbase, then in the directory where it is checked out, clone `pyswervedrive` and deploy.