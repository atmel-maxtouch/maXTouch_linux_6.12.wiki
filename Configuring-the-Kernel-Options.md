Configuring the Kernel Options for Build
----------------------------------------

Before the kernel can be built, the build options must be set up. These options are used during build time to enable the
software features needed for the development platform and are defined in a **.config** file located in the root directory of the kernel.

The **.config** file is generated using one of the following methods:

* A `make` command applied to a defconfig file or,
* The `menuconfig` application, which provides a menu-driven user interface to enable or disable options

The defconfig file is the Linux kernel definition file for specific architectures and systems. 

Different flavors of these files are located in the _arch/arm/configs/_ directory for various platforms.

For the SAMA7D65 platform, the **sama7_defconfig** file is used for default initialization settings.

The **.config** file is generated using the defconfig file by using the following command:

    make ARCH=arm sama7_defconfig

The **.config** file is automatically generated from the `make` command. The resulting **.config** file will contain the following two entries that allow the touchscreen support to be enabled and built-in with the kernel image:

    CONFIG_INPUT_TOUCHSCREEN=y
    CONFIG_TOUCHSCREEN_ATMEL_MXT=y

Alternatively, the `menuconfig` application can be used to generate the **.config** file. To do this, the **Kconfig** file (located in the _drivers/input/touchscreen/_ directory) must contain the touchscreen option that will be seen in the menu list when the user runs the `menuconfig` application. 

In this case, the config TOUCHSCREEN_ATMEL_MXT entry in the Kconfig file defines a method that allows the user to chose whether the atmel_mxt_ts.c driver is included in the compiled image as built-in code or as a module:

    config TOUCHSCREEN_ATMEL_MXT
    tristate "Atmel mXT I2C Touchscreen"
    depends on I2C
    select FW_LOADER
    help
    Say Y here if you have Atmel mXT series I2C touchscreen,
    such as AT42QT602240/ATMXT224, connected to your system.
    If unsure, say N.
    To compile this driver as a module, choose M here: the
    module will be called atmel_mxt_ts.ko

To run the `menuconfig` option to configure the kernel options, use the following command:

    make ARCH=arm menuconfig

The final modification is an entry in the  **Makefile** located in the _drivers/input/touchscreen/_ directory.

The following addition is made to the **Makefile** to add the compiled maXTouch driver to the list of drivers to be built during compile time.

     obj-$(CONFIG_TOUCHSCREEN_ATMEL_MXT) += atmel_mxt_ts.o

If a loadable module is needed, then the 'make menuconfig' can be used to generate a .ko module flie.
