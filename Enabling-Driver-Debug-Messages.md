dev_dbg
-------

One easy way of debugging the Linux driver is to enable the **dev_dbg** messages that are coded into the driver to help understand the flow of logic.  The messages are facilitated by the printk function used as a basis for kernel logging.

The prints messages from the kernel are based on levels.  Error messages are sent using the **dev_err** symbol and are sent at level 3.  Messages that are considered informative are sent using **dev_info** at level 6.  The **dev_dbg** messages are not typically enabled during normal operation of the driver.  

The main mechanism used to enable these messages is adding a debug statement to the very top of the Linux driver before compiling.

    #define DEBUG      /* Can be added to the driver to get dev_dbg messages, first line */

To print the debug messages, if they do not appear in the terminal, set the print level.

    dmesg -n 8 or echo 8 > /proc/sys/kernel/printk

Alternatively, the debug messages can be dynamically enabled if the CONFIG_DYNAMIC_DEBUG is enabled in the kernel configuration (.config).  

The following command can be used, if dynamic debugging is enabled:

    echo -n 'module atmel_mxt_ts +p' > /sys/kernel/debug/dynamic_debug/control

The debug messages will be printed from this file
 
Example debug output from enabling dynamic controls:

    [ 1258.383765] atmel_mxt_ts 2-004b: [0] release
    [ 1258.386530] atmel_mxt_ts 2-004b: message: 2b 00 00 00 00 00 00 00 00 00
    [ 1258.450209] atmel_mxt_ts 2-004b: id:[0] type:1 x:1079 y:721 a:00 p:01 v:00
    [ 1258.453011] atmel_mxt_ts 2-004b: message: 2b 01 00 00 00 00 00 00 00 00
    [ 1258.455126] atmel_mxt_ts 2-004b: id:[0] type:1 x:958 y:730 a:00 p:01 v:00
    [ 1258.458726] atmel_mxt_ts 2-004b: id:[0] type:1 x:964 y:734 a:00 p:01 v:00
    [ 1258.462988] atmel_mxt_ts 2-004b: id:[0] type:1 x:968 y:738 a:00 p:01 v:00
    [ 1258.467257] atmel_mxt_ts 2-004b: id:[0] type:1 x:971 y:742 a:00 p:01 v:00
    [ 1258.471530] atmel_mxt_ts 2-004b: id:[0] type:1 x:975 y:749 a:00 p:01 v:00
    [ 1258.475727] atmel_mxt_ts 2-004b: id:[0] type:1 x:978 y:756 a:00 p:01 v:00
    [ 1258.492412] atmel_mxt_ts 2-004b: id:[0] type:1 x:982 y:778 a:00 p:01 v:00
    [ 1258.499460] atmel_mxt_ts 2-004b: id:[0] type:1 x:988 y:793 a:00 p:01 v:00
    [ 1258.515067] atmel_mxt_ts 2-004b: id:[0] type:1 x:1006 y:828 a:00 p:01 v:00
    [ 1258.522086] atmel_mxt_ts 2-004b: id:[0] type:1 x:1017 y:849 a:00 p:01 v:00
    [ 1258.538721] atmel_mxt_ts 2-004b: id:[0] type:1 x:1042 y:878 a:00 p:01 v:00
    [ 1258.545804] atmel_mxt_ts 2-004b: id:[0] type:1 x:1056 y:893 a:00 p:01 v:00
    [ 1258.561491] atmel_mxt_ts 2-004b: id:[0] type:1 x:1066 y:906 a:00 p:01 v:00
    [ 1258.568621] atmel_mxt_ts 2-004b: id:[0] type:1 x:1070 y:916 a:00 p:01 v:00
    [ 1258.584070] atmel_mxt_ts 2-004b: id:[0] type:1 x:1059 y:929 a:00 p:01 v:00

 To disable dynamic control, use the command:

    echo -n 'module atmel_mxt_ts +p' > /sys/kernel/debug/dynamic_debug/control
