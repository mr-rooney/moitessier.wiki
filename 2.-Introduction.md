Moitessier HAT - a short Introduction
=====================================

The __Moitesser HAT__ is named after the famous sailor [Bernard Moitessier](https://en.wikipedia.org/wiki/Bernard_Moitessier).
It is a single-board navigation solution for the Raspberry Pi and provides the following features:
* High-sensitivity [dual AIS receiver](http://www.allaboutais.com/index.php/en/) (159.000 MHz to 162.025 MHz, -114dBm)
* High-performance GNSS receiver (embedded patch antenna and external antenna support)
* Sensors (depending on assembly option):
  * Temperature
  * Pressure
  * Humidity
  * 9-axis (gyroscope, accelerometer and magnetometer)
* I2C boot loader (firmware update via Raspberry Pi)
* Standalone usage or in combination with Raspberry Pi (standalone usage requires 3.3V power supply)
* Fully compatible with Raspberry Pi models supporting 40-pin IO header
* 3 status LEDs
* IO headers to interface with spare GPIOs of the Raspberry Pi
* UART signals of Raspberry Pi available on header
* Supports ID EEPROM and automatic driver loading

<img src="http://download.notfallrettung.at/__SHARE__/Moitessier_Logo.png" width="300">

The Moitessier HAT is fully compatible with [OpenPlotter](http://sailoog.com/openplotter), but might be used with any navigation software that can use TTY devices as input source.

The communication with the HAT is established via the device files _/dev/moitessier.spi_ or _/dev/moitessier.tty_, depending on whether you want to use TTY or SPI compatible access.
To configure the HAT (e.g. receiver frequency, GNSS enable/disable etc.) or read device information you have to use 
_/dev/moitessier.ctrl_.

<p align="center"><img src="http://download.notfallrettung.at/__SHARE__/Moitessier_HAT.png" width="800"></p>
