## sysfs

The _**sysfs**_ interface is a virtual file system for exporting kernel objects and is a ram-based file system based on _**ramfs**_.  It provides a means to export kernel data structures, their attributes, and the linkages between them to user-space.

Attributes are created within the driver for direct access to a firmware flash or configuration update (for example,
_**update_fw**_, _**update_cfg**_). 

Other attributes are created to access information obtained by the driver (for example,
_**fw_version**_, _**hw_version**_, _**config_crc**_). 

Store and show functions are created to allow write and read access to the attributes.

When the _**sysfs**_ attributes are created, they appear as files in the _**/sys**_ directory. The path is as follows:

    cd /sys/bus/i2c/drivers/ddddd/b-00xx/

where:

    ddddd = Name of the driver. For instance, "atmel_mxt_ts", "sec_touch", "maXTouch", etc.

    b = I2C Adapter

    00xx = I2C Address

For example:

    cd /sys/bus/i2c/drivers/atmel_mxt_ts/1-004a

Some of these attributes created by the driver are as follows:

• _**fw_version**_ – Gets current firmware version of the device

• _**hw_version**_ – Gets the maXTouch device’s family ID and the variant ID

• _**update_cfg**_ – Used to update the configuration

• _**config_crc**_ – Used to get current configuration CRC from the device

• _**debug_enable**_, _debug_v2_enable_, _debug_notify_ – Attributes used to enable debug messages to be polled
from the dmesg (driver message) buffer or the maXTouch device Message Processor T5 object.

• _**mem_access**_ – Gives access to the I2C address space for mxt-app operation and config loading

• _**mxt_debug_msg**_ – Enables access to the Message Processor T5 messages from the device

### mem_access

The __**mem_access**__ binary attribute provides read and write access to the touch device. 
It is used for updating the configuration, as well as, provides access to the device when using the **mxt-app** application. 

Permissions to this attribute must be a minimum of 644 to allow data to be buffered between the device and the mxt-app application.

### debug_enable

The **_debug_enable_** attribute allows the user to turn on messages that would directly come from the Message
Processor T5 object. These messages can be enabled by echoing a “1” to the debug_enable attribute.

    echo “1” > /sys/bus/i2c/drivers/atmel_mxt_ts/1-004a/debug_enable
    atmel_mxt_ts 1-004a: debug enabled
    atmel_mxt_ts 1-004a: message: 31 94 90 02 b2 01 00 00 00 00
    atmel_mxt_ts 1-004a: message: 31 91 91 02 b2 01 00 00 00 00
    atmel_mxt_ts 1-004a: message: 31 91 92 02 b2 01 00 00 00 00
    atmel_mxt_ts 1-004a: message: 31 91 93 02 b2 01 00 00 00 00

### Improved Debug Interface

An enhanced debug interface is supported in the driver for message debug output. This consists of the following _sysfs_
attributes:

    debug_v2_enable
    debug_notify
    mxt_debug_msg (binary attribute)

The interface is enabled using debug_v2_enable.

The interface does not use dmesg. Instead, messages can be read from the _**mxt_debug_msg**_ binary attribute. The
_**debug_notify**_ attribute can be polled synchronously to determine if there are more messages to be read from the buffer.
