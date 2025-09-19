Loading the Touch Driver as a Module
------------------------------------

Development and testing of the touch driver is done both as a built-in driver and a loadable kernel module (LKM).

If the touch driver is built-in, then take note of any dependencies that may be required, such as a hardware cipher engine.
These drivers that manage the use of any hardware ciphers should be started before the touch driver if encryption is required.

If the touch controller is to be updated through a configuration file (maxtouch.cfg) at system startup, then the touch driver will need to be compiled as a module. 

Before the kernel is built, the defconfig file can be modified to create a driver module (atmel_mst_ts.ko).  Typically a GUI based terminal tool **_menuconfig_** can be used to modify the .config file used for kernel configuration.

The .config file located at the root of the kernel repository and should have a entry similar to below:

    CONFIG_TOUCHSCREEN_ATMEL_MXT=m

After the driver module is built, the user can install the module using the following command for testing

    insmod atmel_mxt_ts.ko

You can remove the module with the following command:

    rmmod atmel_mxt_ts.ko

The following commands can be used to ensure the correct permissions are set up for the driver module once it is
installed:

    chmod 0777 /sys/bus/i2c/drivers/atmel_mxt_ts/1-004b/debug_enable
    chmod 0777 /sys/bus/i2c/drivers/atmel_mxt_ts/1-004b/mem_access
    write /proc/sys/kernel/dmesg_restrict 0

The chmod and dmesg_restrict lines are used to allow debug access to the chip during integration and debugging.

For more details see the [Configuring the Kernel Options](https://github.com/atmel-maxtouch/maXTouch_linux_6.12/wiki/Configuring-the-Kernel-Options) page.





