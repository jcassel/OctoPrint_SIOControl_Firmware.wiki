When using Ubuntu 22.04 and maybe some others, I have found that the UART for the SIOController may not show up in the ports list in OctoPrint. 

This can be because some newer OS Versions... 22.04 for instance have a braille reader driver installed by default. And it will disconnect anything that it detects on ttyUSB0 that does not respond as a BRLAPI compliant device.  Pretty dumb thing to do. But it is rather easy to remove this driver.

You know you have this issue if you do a lookup in your terminal to see what ports are available. 
`dmesg | grep tty`

And you get a message that includes something like this:

`usbfs: interface 0 claimed by ch341 while 'brltty'`

To remove the driver, just remove the brltty package.

`sudo apt remove brltty`

If you don't want to remove it for some reason... Maybe you need it. You can try this.

`sudo systemctl stop brltty; sudo systemctl disable brltty`

Once removed or disabled, you will have to unplug and replug in your SIO Controller board. 

You should now get the port for the SIO Controller listed in OctoPrint as `/dev/ttyUSB0`

