The maXTouch device contains a configuration which is stored in the device’s non-volatile memory (NVM). 

Using the  maXTouch Studio application, users can create a configuration optimized for their target sensor.
The mxt-app application and maXTouch Studio tools can save configuration files in two formats: extended
configuration format and RAW format. 

Configurations should be saved in RAW format when using the Linux driver.

An example of the header from a .raw file is as follows:

    OBP_RAW V1
    A4 03 23 AA 00 00 00
    FCDAB2
    C05DF0

Note that the first line of the .raw file contains the string “**OBP_RAW V1**” to indicate that the configuration was generated in the RAW format.

There are several methods to update the configuration of the device:

* Through the `mxt-app` userspace application
* Triggered from the sysfs attribute _update_cfg_
* Automatically, upon driver probe