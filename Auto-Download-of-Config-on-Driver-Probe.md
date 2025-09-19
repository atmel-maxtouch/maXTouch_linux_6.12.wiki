Automatically Downloading the Configuration on Driver Probe
-----------------------------------------------------------

The touch controller configuration can be loaded after the maXTouch Linux driver is probed.

Depending on the requirements upon the system, it is common practice to reload the configuration on a routine basis.

To ensure that the configuration can be loaded during driver probe, it is recommended to compiled the driver as a
module. System calls for loading configuration or firemware may not be available until the root file system is completely done booting up. 

The typical error message that is seen on boot up in the kernel dmesg dump is the following

    "Direct firmware load for maxtouch.cfg failed with error -2"

This occurs if the file system is not yet ready or the configuration file is not present to be loaded.