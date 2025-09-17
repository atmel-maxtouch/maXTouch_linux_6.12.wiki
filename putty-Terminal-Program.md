To monitor activity during flashing and accessing the SAMA7D65 board, the Linux putty terminal application is used for
serial communication. The putty terminal program is used throughout this documentation to communicate to the
driver and exercise the various features that are supported by the maXTouch devices.

To install putty enter the following commands in the terminal window.
 
`sudo apt-get update`

`sudo apt install putty`

A USB to TTL serial cable is required to connect from the USB port of the PC to the J35 UART DEBUG port of the SAMA7D65
evaluation board.

To find the USB port that is used for the USB to TTL serial cable, identify the USB connection by monitoring the last
lines of the dmesg command when the cable is plugged into the local PC. This will provide the device name assigned
by the Linux operating system. For example, in the dmesg listing below, the device /dev/ttyUSB0 will be used to
configure the terminal emulator (as in text below).

    [102738.193506] usb 1-2: new full-speed USB device number 19 using xhci_hcd
    [102738.705140] usb 1-2: New USB device found, idVendor=0403, idProduct=6001, bcdDevice= 6.00
    [102738.705147] usb 1-2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
    [102738.705148] usb 1-2: Product: TTL232R-3V3
    [102738.705164] usb 1-2: Manufacturer: FTDI
    [102738.705165] usb 1-2: SerialNumber: FT90JBJL
    [102738.830170] usbcore: registered new interface driver usbserial_generic
    [102738.830183] usbserial: USB Serial support registered for generic
    [102738.833169] usbcore: registered new interface driver ftdi_sio
    [102738.833176] usbserial: USB Serial support registered for FTDI USB Serial Device
    [102738.833189] ftdi_sio 1-2:1.0: FTDI USB Serial Device converter detected
    [102738.833222] usb 1-2: Detected FT232R
    [102738.837983] usb 1-2: FTDI USB Serial Device converter now attached to ttyUSB0

The following settings should be used for putty terminal.

Baud rate settings: 115200, 8bits, parity none, 1 stop bit, no flow control

**Logging**

If logging is required, the putty configuration menu can be used to select logging.
Select _**Printable Output**_, for example, to record session data to a putty.log file.
