## Module Steer
* BAG Motor (currently) connected to VersaPlanetary 100:1 gearbox used for steering
* Note that encoder is on *output*, meaning it is [in fact 1:1 with steering of module](https://github.com/thedropbears/pyswervedrive/wiki/Encoders), so do not need to worry about gear ratio.
    * This library only intends to support 1:1 absolute encoding for steer encoders, so this ratio is not reconfigurable.
* There is a lot of play in the module rotation itself (probably around +-10 degrees). This can be measured by the software, however, as most of the play is *in* the gearbox (which comes before the encoder in the rotation power transmission).


## Module Drive
* Mini CIM motor (currently) connected to CIMCoder, with 5.43956:1 gear ratio.
    * This gear-ratio is reconfigurable using the module configuration.
* Encoder is on the *input* to the gear reduction, meaning that counts from the encoder must be scaled by the gear ratio to get the output movement, and there is significant play in the gear train which cannot be measured by our encoder
* 3 inch Colson wheel driving

## CAD
If for any reason you require the CAD of the modules, you may access it [here](https://cad.onshape.com/documents/645dddf698c279b22b8a29b4/w/00a0bf28c8b67e956063c43c/e/c7963912b1ac55a7410f753a)