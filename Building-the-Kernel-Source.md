Building the Kernel
-------------------

Once the build options have been added to the **.config** file, the kernel can be built.

Before building the kernel from source, an ARM cross compiler toolchain is required.

For this development platform, the ARM GNU Toolchain below was used.

     wget -c https://developer.arm.com/-/media/Files/downloads/gnu/13.2.rel1/binrel/arm-gnu-toolchain-13.2.rel1-x86_64-arm-none-linux-gnueabihf.tar.xz

Next, the toolchain can be uncompressed to a location on the development system:

     tar -xf arm-gnu-toolchain-13.2.rel1-x86_64-arm-none-linux-gnueabihf.tar.xz

Then add the PATH to your ~/.bashrc profile.
     
     export PATH="/home/<username>/bin/arm-gnu-toolchain-13.2.rel1-x86_64-arm-none-linux-gnueabihf/bin:$path"

Then add the following system environment variables for the GNU compiler to the PC, use the following command:

    export CROSS_COMPILE=arm-none-linux-gnueabihf-
    export ARCH=arm

To build the kernel:

    make

This will build the kernel and place the resulting compiled kernel image (**zImage**) in the _arch/arm/boot_ directory.
A new device tree binary file will also be compiled with the resulting file **at91-sama7d65_curiosity.dtb** being located in the _arch/arm/boot/dts_ directory.

The **zImage** can now be incorporated with the .itb (Flattened Image Tree file) and added as a new file to the demo project.
