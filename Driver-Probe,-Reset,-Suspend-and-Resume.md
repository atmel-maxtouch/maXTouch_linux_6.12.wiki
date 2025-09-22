When the Linux OS starts, the driver probe() function is responsible for initializing the touch driver and associated hardware.  During this process, certain data structures for sysfs and debugfs are initialized along with the registration of the touch input device.  Initialization of interrupts and setup for the input event interface for the delivered touch coordinates are also done.

During driver probe, a reset of approximately 100 ms is performed. Note that the maXTouch device’s RESET line is
defined in device tree as ACTIVE_LOW, so a `gpiod_set_value` system call of 1 to the `reset_gpio` variable will activate the RESET line, effectively setting it low. The driver code is as follows:

    #define MXT_RESET_INVALID_CHG 100 /* msec */

    if(!(IS_ERR(data->reset_gpio))) {
    dev_info(&client->dev, "Resetting chip\n");
    msleep(MXT_RESET_GPIO_TIME);
    gpiod_set_value(data->reset_gpio, 1);
    msleep(MXT_RESET_INVALID_CHG);
    gpiod_set_value(data->reset_gpio, 0);
    }

After completion of the driver start, the power management of the Linux kernel will typically place the driver into suspend.  Here the driver's mxt_stop() function executes code to place the touch controller into deep sleep mode.  When the system resumes, the driver's mxt_start() function will restart the touch acquisition and resume normal operation. 