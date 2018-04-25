Using the HAT
=============

Prerequisite
------------

* Raspberry Pi with preinstalled [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) (or similar distribution)
* Mounted HAT (with programmed ID EEPROM)
* Installed Moitessier [debian package](Source-Code)

Reading AIS/GNSS data from the HAT
----------------------------------

```
raspi> cat /dev/moitessier.tty
```
or
```
raspi> cat /dev/moitessier.spi
```

Enabling the AIS simulator
--------------------------
The simulator can be used to test the communication between Raspberry Pi and HAT without receiving real AIS signals. The HAT will generate two simulated AIS targets in the Mediterranean Sea.

1. To enable the simulator you must set the appropriate configuration in the _config.xml_ file:
```
raspi> nano ~/moitessier/app/moitessier_ctrl/config.xml
```
2. Change the relevant parameters in section _\<simulator>_
3. Write the configuration to the HAT:
```
raspi> cd ~/moitessier/app/moitessier_ctrl/ && ./moitessier_ctrl /dev/moitessier.ctrl 5 config.xml
```

Changing the receiver settings
------------------------------
You might want to change the receiver settings (e.g. receiving frequency, automatic frequency control range, etc.) for testing purpose. 

1. Modify the parameters in section _\<receiver>_ of the _config.xml_ file:
```
raspi> nano ~/moitessier/app/moitessier_ctrl/config.xml
```
2. Write the configuration to the HAT:
```
raspi> cd ~/moitessier/app/moitessier_ctrl/ && ./moitessier_ctrl /dev/moitessier.ctrl 5 config.xml
```

Reading HAT information
-----------------------
__Statistics__
```
raspi> cd ~/moitessier/app/moitessier_ctrl/ && ./moitessier_ctrl /dev/moitessier.ctrl 0
```

__Device information__
```
raspi> cd ~/moitessier/app/moitessier_ctrl/ && ./moitessier_ctrl /dev/moitessier.ctrl 1
```

LED status information
----------------------
<p align="center"><img src="http://download.notfallrettung.at/__SHARE__/Moitessier_LEDs.png" width="400"></p>

__AIS LED__
* LED switched on: No AIS data reception
* LED flashing at variable/inconsistent frequency: AIS data is received


__GNSS LED__
* LED switched on: No GNSS fix
* LED flashing once per second: GNSS fix


__ERROR LED__
* LED switched off: No error occurred
* LED flashing at variable/inconsistent frequency: Internal buffer overflows (the data is processed to slowly by the Raspberry Pi)
* LED flashing at consistent frequency: system error (read the device information to get system error code)
