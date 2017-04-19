##  Linux serial-console wiki!

You will need a DB9-M cable and a USB to serial cable

find out information about your serial ports

`$ dmesg | egrep --color 'serial|ttyS'`

Display detected system's serial port

`$ dmesg | grep tty`

**setserial command**

setserial is a program designed to set and/or report the configuration information associated with a serial port. This information includes what I/O port and IRQ a particular serial port is using, and whether or not the break key should be interpreted as the Secure Attention Key, and so on. Just type the following command:

`# setserial -g /dev/ttyS[0123]`

**Connect to the APU2 from the terminal:** `screen /dev/tty.usbserial 115200` (note: your device might be different, look for devices with tty and serial in their name)

**For more information see link below:**

[nixCraft](https://www.cyberciti.biz/hardware/5-linux-unix-commands-for-connecting-to-the-serial-console/)




