![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/SmartScan_header.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------
# How to set the device up.
* The cable of the sensor should go trough the blocks on top of the glove. This is designed for good cable management. After that put the sensor in the press fit. This can be done before or after you pull on the glove.
* The velcro strap with a 3d printed chip to it is for the reference sensor. Just put the sensor in the press fit and the velcro strap around the leg 
right under the knee.
* The TrakSTAR device should be connected like shown in the pictures below:
![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/WhatsApp%20Image%202021-07-02%20at%2009.55.11x.jpeg)
![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/WhatsApp%20Image%202021-07-02%20at%2009.55.11%20(1)x%20(1).jpeg)
---------------------------------------------------------------------------------------------------------------------------------------------------------
![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/hardware.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------
# How to start the software.
* For the software it is required to use Visual Studio 2019 or Visual Studio Code 2019.
* Once the environment is running it's necessary to setup a few settings before debugging, see page 'Development'. 
* To start the application you can press the 'run' button or F5. The application will boot up, this takes around half a minute.
* To start debugging, see 'Development'
# Note!
* DON'T PUTT ANY METAL NEAR THE TRANSMITTER!!!
* Don't take the black 3d printed savers of the connectors from the sensors. These are designed to make sure the connectors don't break, since this is a very fragile part of the sensor.
* Don't take the senor out of the press fit by pulling the cable. The cable is fragile as well and the press fit is strong, so it will break. Take the sensor out by lifting the part that sicks out up.
* Be nice to the glove. It is manual sewed by other students, so it can take a while to repair it or you have a sewing kit.
# Pictures
## Procedure clinician
![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/procedureGlove1.jpeg)
---------------------------------------------------------------------------------------------------------------------------------------------------------
![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/procedureGlove2.jpg)
---------------------------------------------------------------------------------------------------------------------------------------------------------
![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/procedureGlove3.jpeg)
---------------------------------------------------------------------------------------------------------------------------------------------------------
## CloudCompare models
Filtering precision = 4 degrees Celsius

![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/filterPrecision4PC.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------
Outlier treshold = 125 mm

![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/tresHold125PC.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------
Reference points = 4

![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/referencepoints4PC.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------
Measurement rate = 255 Hz (highest possible)

![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/255hzmodelPC.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------
## Artificial intelligence process
Raw measurement on foot model FP1

![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/Pitch_raw.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------
Filtered foot model with corrections

![](https://github.com/Fontys-engineering/smart-scan/blob/develop/wiki_img/Pitch_AICorrection.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------