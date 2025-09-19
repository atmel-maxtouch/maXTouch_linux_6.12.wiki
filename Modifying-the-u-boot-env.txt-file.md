Modifying the U boot env.txt File
---------------------------------

The U-boot environment binary file **u-boot-env.bin** contains the u-boot parameters for the SAMA7d65 board in binary format.
The plaintext format of the .bin file can be found in the **u-boot-env.txt** file.  This text file is used to create the .bin image using the mkenvimage kernel tool.  

The u-boot-env.txt defines the address locations where the kernel will be loaded, the size of the fit image, and a number of display panel options.  In our development system, we will customize the **headless** u-boot-env.txt to load the sama7d65_curiosity_lvds_custom.dtbo file using NewVision display parameters.

To customize the the **u-boot-env.bin** file, we use a script called **create_env.sh**.

Start by downloading the u-boot source code repository. A tool called **mkenvimage** will be needed to create a new
**u-boot-env.bin** file with the correct size for the new compiled **zImage**. 

The **mkenvimage** file is located in the _u-boot-at91/tools/_ directory. Use the following commands to get the u-boot source and make the **mkenvimage** tool:

    git clone git://github.com/linux4sam/u-boot-at91.git
 
Checkout version

    git checkout linux4microchip+sama7d65-202502

Compile the defconfig file and code.  (Follow steps in **[Building the Kernel Source](https://github.com/atmel-maxtouch/maXTouch_linux_6.12/wiki/Building-the-Kernel-Source)** to obtain the cross compile toolchain) 

    make sama5d3_xplained_nandflash_defconfig
    make

Now create the shell script file within the demo project directory.  The file contains paths to the local repositories holding the .itb file and newly compiled mkenimage tool.  The script will be named **create-env.sh** with the following content:

    #!/bin/bash
    MKENV=/home/<user-directory>/projects/linux612/u-boot-at91/tools/mkenvimage
    UBENV=/home/<user-directory>/Downloads/linux4sam-oecore-sama7d65_curiosity-headless-2025.04/u-boot-env.bin
    fitImage=/home/<user-directory>/projects/master/test/dt-overlay-at91/sama7d65_curiosity.itb
    fitLoadAddr=0x63000000
    fitSize=$(wc -c $fitImage | cut -d ' ' -f 1)
    hexSize=$(printf "0x%x" $fitSize)
    dtbAddr=0x00180000
    envSize=0x20000
    rm -f $UBENV
    $MKENV -r -s $envSize -o $UBENV << EOF
    baudrate=115200
    eth_phy=lan8840
    wilc=
    bootargs=console=ttyS0,115200 mtdparts=atmel_nand:256k(bootstrap)ro,768k(uboot)ro,256k(env_redundant),256k(env),6656k(itb)ro,-(rootfs) rootfstype=ubifs ubi.mtd=10 root=ubi0:rootfs rw atmel.pm_modes=standby,ulp0
    bootcmd=nand read 0x63000000 0x00180000 $hexSize; bootm 0x63000000#kernel_dtb#lvds_custom#\${eth_phy}
    bootdelay=1
    stderr=serial
    stdin=serial
    stdout=serial
    EOF

Replace user-directory in the script with your home directory.  Set the permissions for the shell script:

    chmod 777 create_env.sh

Finally run the shell script to create a new **u-boot-env.bin** file for the newly compiled **zImage** in the demo project folder:

    ./create_env.sh