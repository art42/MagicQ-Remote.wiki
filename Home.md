#Welcome to the MagicQ-Remote wiki!

This python library is used to control MagicQ via TCP/IP remote protocol. MagicQ must be out of demo mode and be configured to send and/or receive remote commands without header for this script to work. At this time the script does not send the MagicQ header on transmit.  
  
### MagicQ Settings
SETUP > Network - Ensure IP address, Subnet mask, and Gateway address are configured correctly  
SETUP > Network > Ethernet remort protocol = ChamSys Rem (tx + rx no header)  
SETUP > Network > Send to Applications on this PC - sent how you want (the python program cannot receive from same PC that runs MagicQ)  
SETUP > Network > Playback sync port - this is the port that we will be connecting to (6553 is default)
SETUP > Multi Console > Enable remote control = Yes  
SETUP > Multi Console > Net session mode = None  
  
### References:  
[MagicQ Manual - Chapter 31. ChamSys Remote Protocol Commands](https://secure.chamsys.co.uk/help/documentation/magicq/ch31.html)  
[MagicQ Manual - Chapter 32. Controlling MagicQ using TCP/IP](https://secure.chamsys.co.uk/help/documentation/magicq/ch32.html)  
<https://chamsys.co.uk>
