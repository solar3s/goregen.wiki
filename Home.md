[![FR](https://user-images.githubusercontent.com/1699009/26895519-243d689e-4bc2-11e7-8f21-ba912c37d136.png) v.f.](https://github.com/solar3s/goregen/wiki/Maison)

This is a quick overview of how to install the pre-requisite software to successfully get in touch with your own Regenbox via `goregen`  

But first :

Slack
-----

So far the easiest way to get live help if you're struggling is at https://regenbox.slack.com/  
To get auto-invited you need to enter your e-mail address here https://jdid.co/regenbox/slack/

Obviously if you're not struggling you're also very welcome!

Contributing
------------

The project is oh-so-young and needs help from everyone.  
Testing and documenting comes to mind, this very wiki for instance needs love & feedback and evolution with the project, any form of contribution to the code-base is also definitely welcome, for now no specifics are in place but usual guidelines apply. In any case, slack.

#### Bug reports
Should you encounter a bug, please provide as much information as possible and post an issue if it's not already there : https://github.com/solar3s/goregen/issues - if you're not sure, slack.

Installation pre-requisites
---------------------------

2 bricks are needed for `goregen` to work  
  * your platform's driver for communicating with your usb/serial device  
  * `avrdude` program, if you don't already have it from Arduino IDE, which is used to upload c++ code to the Regenbox
  * OR, as an alternative to `avrdude`, the [Arduino IDE](https://www.arduino.cc/en/main/software)


### USB to serial driver
#### on windows
windows automatic update should work. Simply plug-in the device and wait for windows to install the driver automatically. You should be able to see the device in the `Printers & Devices` section from `Configuration Panel` as a serial device on port COMX.

If that's not the case, here is a pair of drivers that you can try, until you see your device (beware though, depending on the Arduino chip you have and where it came from some drivers work, others don't)
http://www.prolific.com.tw/US/ShowProduct.aspx?p_id=225&pcid=41  
http://www.ftdichip.com/FTDrivers.htm  

#### on osx
here is a list of osx drivers that could or could not work, try them in order :
- http://www.codenuke.net/2015/01/nodemcu-install-ch340-usb-to-serial-for-yosemite.html
- http://www.prolific.com.tw/US/ShowProduct.aspx?p_id=229&pcid=41
- http://www.ftdichip.com/Support/Documents/InstallGuides.htm

Other useful resources: 
- http://forum.arduino.cc/index.php?topic=101052.0
- http://www.homautomation.org/2015/02/05/how-to-use-arduinos-with-ch340g-ch341g-serialusb-ftdi-chip/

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

Flash Arduino (for the welders & other OEM Arduino unwrappers)
--------------------------------------------------------------

To upload `goregen`'s firmware on a brand new Arduino (or to flash again a not-brand-new Arduino), you need to run  
`$ todo`

If `avrdude` isn't found in your environment's path, a direct path to the binary will be asked. Navigate either to where you downloaded/installed avrdude, or if you went the Arduino way, it should be somewhere around `C:\todo`.

`avrdude not found. Provide full path to avrdude executable: `

