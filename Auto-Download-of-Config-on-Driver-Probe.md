Automatically Downloading the Configuration on Driver Probe
-----------------------------------------------------------

The touch controller configuration can be loaded at driver probe. For production devices it is desirable to have the maXTouch driver
check the configuration on every boot and upload, if necessary. 

This guards against problems caused by the configuration being changed and allows the initial configuration to be set when the firmware is updated.

To ensure that the firmware and configuration can be loaded during driver probe, the driver must be compiled as a
module. The system calls for loading firmware and configuration are not yet available until the root file system is booted. 

The typical error message that is seen on boot up in the dmesg dump is the following

    "Direct firmware load for maxtouch.cfg failed with error -2"

This occurs if the file system is not yet ready or the configuration file is not present.