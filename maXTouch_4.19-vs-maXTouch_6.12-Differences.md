Differences between the driver in kernel 4.19 and kernel 6.12
--------------------

There are some differences between the maXTouch Linux driver within the 4.19 kernel as compared to the maXTouch Linux driver within the 6.12 kernel.

The following changes are listed below with some added descriptions of change.

> * mxt_probe() function -- Kernel 6.12 probe() function drops **_'struct i2c_device_id'_** argument
> * Header file -- unaligned.h for get_unaligned_le16() function relocated to include/linux/ directory
> *   

