I2C Driver -- atmel_mxt_ts.c
----------------------------

The Linux mainline kernel (www.kernel.org) contains a driver for the maXTouch touch controllers for I2C-based communication.
The driver was originally added in kernel version 2.6.36 and was called **qt602240**. It was later renamed to **atmel_mxt_ts** in version 2.6.39 onwards.

The atmel_mxt_ts driver is still present in the latest version of the mainline kernel and is located below:

https://github.com/torvalds/linux/blob/master/drivers/input/touchscreen/atmel_mxt_ts.c

The main purpose of the maXTouch Linux driver is to read touch events from the input device and send the touch coordinates to
the Linux input subsystem. Event handlers distribute the events from the device typically to user-space applications that
use the information to determine the location of the touch.

Events are generated when a user touches the touchscreen and interrupts are sent to the Host. These interrupts are
received by the touch driver, which then initiates a read from the input device. Events can come from a finger, stylus,
glove or a hovering object.

For debugging purposes, the input touch driver uses the sysfs filesystem to provide an interface to the kernel by
creating sysfs files within userspace. These files can be used to support firmware or configuration updates, and also
to provide information about the input device.

There have been many additions to the driver to fix bugs and improve support for the various maXTouch devices.
Over time, the mainline kernel touch driver has been simplified.  The current driver supports added features such as functional safety, KoD, multiple touchscreens, sliders and full support for mxt-app using both sysfs and i2c-dev interfaces for debug.

The primary focus of development for the maXTouch Linux repository is to continuing to enhance the touch driver for new products.