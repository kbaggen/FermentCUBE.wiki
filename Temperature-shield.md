# Temperature shield (DS18B20 adapter)
 
A small adapter board for the DS18B20 temperature probe. It carries the 4.7 kΩ
resistor between data and VCC and a screw terminal for the probe, so you do not
solder wires to the logger.
 
## You need
* A DS18B20 probe (waterproof)
* The temperature shield (or a board with a screw terminal and a 4.7 kΩ resistor)
 
## Connect it
| Logger | GND | Data | VCC |
|---|---|---|---|
| ESP32-S3 DevKitC-1 | G39 | G40 | G41 |
| AtomS3 / AtomS3 Lite | G5 | G7 | G6 (3V3) |
 
Probe wires: black to GND, yellow to data, red to VCC. Probe wire colours can differ, so check the ones on yours.
 
## Check it
Open the logger's web page. The temperature shows in the readings. If it shows
nothing, set the probe pin on the Pins page of the settings, or pick "Not used"
if you have no probe.
 
## If it does not work
* Swap data and VCC if the probe gets hot. Unplug it at once.
* Check the 4.7 kΩ resistor sits between data and VCC.
* Use a different probe to rule out a bad one.
 