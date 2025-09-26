-------

The device tree source files, overlays, and associated include files describe the hardware resources assigned from the SAMA7D65 MPU chip to support communication to the touch controller.

For the SAMA7D65 Curiosity board, the location of the main .dts file is at the following location _/arch/arm/boot/dts/microchip/at91-sama7d65_curiosity.dts_,  This defines the common resources for the board, which then overlays can be added later.  

The general device tree overlay repository for the different SAM devices is located at the following link: https://github.com/atmel-maxtouch/dt-overlay-at91.  Within the dt-overlay-at91/samad765_curiosity/ folder, there are several .dtso (device tree overlay source files), used to modify the existing .dtb (device tree blob).

* sama7d65_curiosity_lvds_custom.dtso -- Modified device tree file used to assign resources for the maXTouch controller

* sama7d65_curiosity_lvds_custom.dtbo -- Compiled version of device tree source file

This source files is used to create a Flattened Image Tree file (.itb) that will include the image of the kernel along with the overlay files to be used with the SAMA7D65 board.

Within the sama7d65_curiosity.itb file, the following entries can be found:

    fdt_lvds_custom {
        description = "Device Tree blob New Vision 10.1 inch display panel overlay";
        data = /incbin/("./sama7d65_curiosity/sama7d65_curiosity_lvds_custom.dtbo");
        type = "flat_dt";
        arch = "arm";
        compression = "none";
        load = <0x61300000>;
        hash-1 {
            algo = "crc32";
        };
        hash-2 {
           algo = "sha1";
        };
    };

and

    lvds_custom {
        description = "FDT overlay blob for 10.1 inch new vision lvds display";
        fdt = "fdt_lvds_newvision";
    };


Under the definition of the i2C0 bus, the atmel_mxt_ts compatible driver name is listed in the device tree file.  Use of DMA mode in the i2c-at91-master.c driver is also disabled to prevent I2C bus **timeout **errors.

     &i2c0 {
         #address-cells = <1>;
         #size-cells = <0>;
         dmas = <0>, <0>;       /* Added to disable use of DMA mode */
         .
         .
         .
       
The sama7d65_curiosity_lvds_custom.dtso file has been modified to contain the following lines:

    atmel_mxt_ts@4b {
    compatible = “atmel,atmel_mxt_ts”;
    reg = <0x4b>;    /* Device slave address */
    interrupt-parent = <&pioa>;
    reset-gpios = <&pioa PIN_PC3 GPIO_ACTIVE_LOW>;
    interrupts = <PIN_PB16 0x2>; /* Falling edge only */
    pinctrl-names = “default”;
    pinctrl-0 = <&pinctrl_mxt_irq &pinctrl_mxt_rst>;

    resync-enabled;   /* Set if resync logic required for HA protocol */

    /* Used to modify config filename. If not present, no config update attempted */
    atmel,cfg_name = "maxtouch.cfg";

    /* Customize if config space is encrypted */
    xyswitch = <1>;
    inverty = <1>;
    invertx = <1>;
    atmel,x-range = <1023>;
    atmel,y-range = <1023>;
    atmel,tch-aux = <0>;
    atmel,xsize = <0>;
    atmel,ysize = <0>;

    vdda-supply = <&mic23150_reg>;   /* LDO used on the the LVDS panel, enable pin control here */
    vdd-supply = <&vdd_3v3>;         /* LDO used on SAMA7D65 board */
    };

    1. The device slave address is set to 0x4b.
    2. The reset line is active low and uses pin PC3
    3. The interrupt line is set to falling edge triggered using pin PB16
    4. The resync logic is enabled and used if the device is using HA protocol
    5. The configuration file name is defaulted to "maxtouch.cfg"
    6. The orientation of the sensor is defined in device tree, used if configuration is encrypted
    7. The device tree variable "vdd_3v3" and "mic23150_reg" define the voltages used for the touchscreen
       a. These voltages are specific to the SAMA7d65 development board
