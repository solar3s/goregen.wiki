[![FR](https://user-images.githubusercontent.com/1699009/26895519-243d689e-4bc2-11e7-8f21-ba912c37d136.png) v.f.](https://github.com/solar3s/goregen/wiki/Upgrading-firmware-FR)

The Regenbox's Arduino (should) come pre-installed with `goregen` firmware, but in case you want to replace or use a new Arduino board, or if a major version is released requiring firmware upgrade, or if you used the original console program `regenbox.ino`, you'll have to upload `goregen` firmware on the board by yourself.

You can achieve it using the [Arduino IDE][1] - this step first requires that you have drivers installed for your Arduino board, see the [drivers section][2].

### Download & install Arduino IDE

From [https://www.arduino.cc/en/main/software][1]

### Open `firmware.ino` in Arduino IDE

Launch Arduino IDE, and open the file `firmware.ino` shipped with your release of `goregen`  

<a href="https://user-images.githubusercontent.com/1699009/28528176-4d4d8422-708d-11e7-9153-0a687702f7e0.png"><img src="https://user-images.githubusercontent.com/1699009/28528176-4d4d8422-708d-11e7-9153-0a687702f7e0.png" align="middle" width="900" /></a>

### Select board type & serial port

From the `Tools` menu, you need to select the `Arduino Nano` board. You should also see your plugged-in Regenbox in the `Port` section, if that's not the case, chances are you don't have working drivers installed; if there are several items here, you need to find & select your Regenbox among the entries.

<a href="https://user-images.githubusercontent.com/1699009/28528382-d1582574-708d-11e7-8a42-63efe8729b82.png"><img src="https://user-images.githubusercontent.com/1699009/28528382-d1582574-708d-11e7-8a42-63efe8729b82.png" align="middle" width="900" /></a>

<a href="https://user-images.githubusercontent.com/1699009/28528385-d3027cd0-708d-11e7-9d2f-1fb01031867c.png"><img src="https://user-images.githubusercontent.com/1699009/28528385-d3027cd0-708d-11e7-9d2f-1fb01031867c.png" align="middle" width="900" /></a>

### Upload firmware

Click on the `Upload` button in the top-left section (the right-pointing arrow), a successful attempt should take about 5 seconds, and look like that:

<a href="https://user-images.githubusercontent.com/1699009/28528788-fd10a46a-708e-11e7-8a34-646a3925d4fe.png"><img src="https://user-images.githubusercontent.com/1699009/28528788-fd10a46a-708e-11e7-8a34-646a3925d4fe.png" align="middle" width="900" /></a>

### gg

That's it, you can now launch `goregen` and expect craziness

[1]: https://www.arduino.cc/en/main/software
[2]: https://github.com/solar3s/goregen/wiki/Driver-installation