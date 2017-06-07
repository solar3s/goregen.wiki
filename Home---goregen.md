Bienvenue !

This is intended for newcomers to get their Regenbox working, it's not easy but it's definitely do-able, if you have any trouble please holler at us on slack, we will try to help, en français aussi !

Slack
-----

Rejoignez-nous sur slack / Come meet with us on slack : https://regenbox.slack.com/  
Récupérez votre invitation / Get invited at : https://jdid.co/regenbox/slack/  

In case you should encounter any difficulty on any part of the project, or just to say hi, please come along on slack.

Installation
------------

There are 2 pieces of software needed for `goregen` to work  
  * your platform's driver for communicating with your usb/serial device  
  * `avrdude` program, if you don't already have it from Arduino IDE, which is used to upload specific arduino code to the Regenbox
  * OR, as an alternative to `avrdude`, the [Arduino IDE](https://www.arduino.cc/en/main/software)


### USB to serial driver
#### on windows
so far, the automatic installer from windows update has been working. Simply plug-in the device and wait for windows to install the driver. In the end you should be able to see the device in the Printers & Devices section from Configuration Panel.

#### on osx
here is a list of osx drivers that could or could not work, try them in order :
- http://www.codenuke.net/2015/01/nodemcu-install-ch340-usb-to-serial-for-yosemite.html
- http://www.prolific.com.tw/US/ShowProduct.aspx?p_id=229&pcid=41
- http://www.ftdichip.com/Support/Documents/InstallGuides.htm

Other useful resources: 
- http://forum.arduino.cc/index.php?topic=101052.0

#### on linux
drivers are included by default in recent linux kernel (2.6 onwards I think), so you should be ok on this end. To check that your device is properly recognized, plug it in and run `dmesg`, or simply check the existence of /dev/ttyUSB* or similar

```
$ dmesg
(...)
[406870.963930] usb 4-1.1: new full-speed USB device number 29 using ehci-pci
[406871.056980] usb 4-1.1: New USB device found, idVendor=1a86, idProduct=7523
[406871.056990] usb 4-1.1: New USB device strings: Mfr=0, Product=2, SerialNumber=0
[406871.056994] usb 4-1.1: Product: USB2.0-Serial
[406871.057400] ch341 4-1.1:1.0: ch341-uart converter detected
[406871.059079] usb 4-1.1: ch341-uart converter now attached to ttyUSB0
$ ls -l /dev/ttyUSB0 
crw-rw---- 1 root dialout 188, 0 Jun  7 12:30 /dev/ttyUSB0
```

### avrdude
#### on windows
The simplest solution here is to install Arduino IDE, read below.

#### on osx
via `Homebrew`  
`$ brew install avrdude`

#### on debian/ubuntu
via `apt-get`  
`$ sudo apt-get install avrdude`

### Arduino IDE
As an alternative to `avrdude`, you can install the complete Arduino IDE from their website: https://www.arduino.cc/en/main/software, which among other great things should contain the avrdude binary for your architecture in `<path/to/Arduino>/hardware/tools/avr/bin/avrdude` on unix systems, and something similar for windows.

Contributing
------------

The project is oh-so-young and needs help from everyone.  
Testing and documenting comes to mind, this very wiki for instance needs love & feedback, any form of contribution to the main code-base is also definitely welcome, for now no specifics are in place but come say hi on slack.
