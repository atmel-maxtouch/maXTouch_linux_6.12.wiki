Differences between the driver in kernel 4.19 and kernel 6.12
--------------------

There are some minor changes between the kernels 4.19 and kernel 6.12 which require changes to the maXTouch Linux driver.

The following changes are listed below with some added descriptions of change.

> * mxt_probe() function -- Kernel 6.12 probe() function drops **_'struct i2c_device_id'_** argument
> * mxt_remove() function -- Kernel 6.12 remove() function no longer returns an INT, is now defined as a VOID
> * Header file -- unaligned.h for get_unaligned_le16() function relocated to include/linux/ directory in kernel
