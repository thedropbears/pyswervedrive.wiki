As of December 9th 2017, the encoders we are using are:

VersaPlanetary Integrated Encoder for measuring Rotation
* 1:1 gear ratio with rotation of module
* Talon SRX details
    * ` CANTalon.FeedbackDevice.CtreMagEncoder_Absolute` feedback device type
    * 1.0 (floating point) counts per revolution.
    * Encoder connected directly to Talon via Ribbon Cable
CIMCoder (mounted to mini CIM) for measuring straight line movement
* [5.43956:1 Gear Ratio](https://docs.google.com/spreadsheets/d/1KKCLoh6eEOVg4lPONfcAK4bpDN_yWwqm74uTnfnhw4M/edit#gid=1560461454) to spinning of wheel
* Talon SRX Details
    * `CANTalon.FeedbackDevice.QuadEncoder` feedback device type
    * 80.0 encoder counts per revolution
    * Encoder connected directly to Talon via [Breakout Board](https://www.vexrobotics.com/217-4398.html)