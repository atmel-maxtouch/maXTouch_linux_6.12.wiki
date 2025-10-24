Programming the SAMA7D65 Curiosity Board
--------------------------------------

Programming the SAMA7D65 Curiosity board requires the use of the SAM-BA application.

You will need a RS232 TTL to USB cable to connect to the development board on the DEBUG J35 header.

To program, place the chip into bootloader mode.

1. Open the "NAND BOOT" J35 jumper
2. Power on the board while holding down the RESET button.
3. Replace jumper J35

Open a terminal in putty to the serial port of the chip and confirm you see the text **"RomBOOT"**.

Issue the following command from the demo project directory _linux4sam-oecore-sama7d65_curiosity-headless-2025.04_ directory:

    ./demo_linux_nandflash.sh

Ensure that the sam-ba programming application is already installed and in the current PATH.

The serial terminal will show the status of the NAND Flash while in programming mode.

When the flashing process has completed, then send the next command to start the board in emulation mode. This step is required to start the boot process.

    ./demo_linux_nandflash_emul.sh