**From version 1.5.0**
You can use two different sensors to track the release of CO2 from your airlock and hence get a measurement of the yeast activity. In SPINDELMATE ver 1.5 and onwards the code contains support for both a MPU6050 for vibration detection of the bubble release and also support for LM393 sound sensor. The MPU6050 needs some isolation against movements, and the LM393 sensor is prone to high sounds and also interference from a fridge/cooler.

### MPU6050 sensor (vibration) for BPM
If you wish you can solder a MPU6050 till the ESP32 to get a measument of the Blop pr. min (BPM) included in the dataset (this only goes for the 2 supported boards ---> https://github.com/kbaggen/SPINDELMATE/wiki/Supported-ESP32):

![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/ec2dd96d-d8f9-4c00-bab0-7439547b421b)






### LM393 Sound Sensor for BPM
For Blops pr min detection (BPM) you can also use LM393 Sound sensor as below to get insight on the activity of yor yeast/fermentation.This fits perfectly into a S-airlock "head", and by adding a smal water ballon for moisture protection it give a pefect fit, and detects the sound when CO2 is released. To get best sound a small hole needs to be drilled into the S-airlock to equalize pressure.

![buidling-sensor](https://github.com/kbaggen/SPINDELMATE/assets/16992918/4ae8565d-bd50-45a8-be51-75e141c6b2e2)
![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/771567a5-9f82-4547-904d-8911c1f6b4c6)




### Diagrams for building
The most easiest version to build is the **"Esp-wroom-32 devkit v1"** where you need less soldering and can go for a solderfree version by the sound sensor. 
![diagram2_esp32](https://github.com/kbaggen/SPINDELMATE/assets/16992918/7ee4d12a-142b-4f0a-ab22-ea2daccbd36c)




Even it might not be widely needed for **Wemos ESP32 D1 mini**, where  most people would likely solder a MPU6050, it is possible to add LM393 Sound Sensor at (3v3, pin05 and pin23):

![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/b29b4fed-ae4b-4857-87f4-aa4a30a459e0)




### Selection/Sensitivity
You control witch sensor to use in SPINDELMATE CLOUD.

![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/cdda78a3-7661-413f-b05a-0c236f77ea1c)

Please enter "1000" for Sound detection. For MPU6050 and hence vibration detrrection, please enter a number higher than 1, but please be aware this number also set the sensitivity of the MPU6050. From experiance and the used TicTax box a value of 4 is most suited, but you can adjust if you see to many or to little blops. For Sound Sensor the adjusment is done directly at the small potentiometer of the sensor. TURN OFF? To turn Blops detection off, please just enter "0". This will also remove the info/graph from the overwiev at various pages.



### Alternative to MPU6050 (none-soldering)
You can use a "Grove - IMU 9DOF v2.0" to replace the MPU6050 + a “GROVE – 4 PIN FEMALE JUMPER TO GROVE 4 PIN CONVERSION CABLE”.  The "Grove – IMU 9DOF v2.0" is costly at around 10 EUR/$, but for users not keen on soldering this is an option.
![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/7ffffc9c-8b56-4105-84b2-ca695b228f0c)




### Outcome
You graph overview will then eventually look like this:
![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/b139f58b-aa32-4922-affb-07a022321e48)

