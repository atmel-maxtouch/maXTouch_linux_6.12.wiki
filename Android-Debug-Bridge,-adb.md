The Android Debug Bridge (adb) is a command-line tool that allows communication between a Host PC and a Android device.

ADB can be downloaded from the [https://developer.android.com/tools/adb](https://developer.android.com/tools/adb) website as a standalone tool.

Or it can be installed using the Android SDK Manager [https://developer.android.com/studio/intro/update#sdk-manager](https://developer.android.com/studio/intro/update#sdk-manager).

In the context of the maXTouch Linux Driver, mxt-app and the maXTouch Studio software, adb is used to provide a bridge to the Android device for tuning and debug purposes.

Common commands used with mxt-app and maXTouch Studio

     adb shell       /* Start interactive shell on local PC to device */
     
     adb push mxt-app /data/local/tmp      /* Push mxt-app to tmp folder */

     adb pull /data/local/tmp/refs.csv     /* Copy references captured using mxt-app to local PC directory */

     adb connect <dut_ip_address:port>     /* Connect over LAN or WLAN to DUT wireless, ip_address of DUT required */ 

     adb reboot      /* Reboot device */

     adb remount     /* Remount /system partition in a writable mode, for debugging only */

     adb root        /* Restarts the adb daemon with root privileges */
     