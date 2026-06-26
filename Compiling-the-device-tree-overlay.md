This section will go through the steps to compile the device tree overlay files and obtain a .itb file image incorporated with the kernel image.

Download the dt-overlay-at91 repository from the atmel-maxtouch Github.

    git clone git@github.com:atmel-maxtouch/dt-overlay-at91.git

Checkout version

    git checkout dt_overlay_2025_07_09_v1.40

Added the environment variables, if not already done:

    export CROSS_COMPILE=arm-none-linux-gnueabihf-
    export ARCH=arm

Add the kernel repository where the updated **zImage** can be found

    export KERNEL_DIR=/home/<user-directory>/projects/maXTouch_linux_6.12/
    export KERNEL_BUILD_DIR=/home/<user-directory>/projects/maXTouch-linux_6.12/

Now compile the sama7d65_curiosity.dtbo files and sama7d65_curiosity.itb file with the following command

    make sama7d65_curiosity.itb

Copy the compiled sama7d65_curiosity.itb file to the demo project directory or reference the location of the file in the script used to create the update u-boot-env.bin file.
