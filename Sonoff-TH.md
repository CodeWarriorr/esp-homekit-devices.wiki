[iTEAD Sonoff TH10/16](https://www.itead.cc/smart-home/sonoff-th.html)

Some initial notes:
* Sonoff TH is recognized as a thermostat. If you want a normal switch without temperature sensor, you can flash the Sonoff_Basic firmware instead.
* Tested and working compatible sensor is **AM2301** (or any DHT22 compatible sensor). Sensor Si7021 doesn't work. Sensor Waterproof DSD18B20 compatibility is unknown.
* Sensor is read every 30 seconds.
* Auto mode has no effect because device has only one relay.
* If you have connected a heater, then you must use Heat mode, and if you have connected a cooler, then you must use Cool mode.
* If sensor fails, relay turn off automatically and LED will flash 5 times.
* You can select operating mode using the Sonoff button. LED will tell you the selected mode:
  * OFF: 1 LED flash
  * HEAT: 2 LED flash
  * COOL: 3 LED flash