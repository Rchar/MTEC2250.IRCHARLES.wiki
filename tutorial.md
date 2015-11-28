# Tutorial

[This is a link to my code](http://www.google.com)

![gps shield](https://github.com/Rchar/MTEC2250.IRCHARLES/blob/master/gpsshield.jpg)


### 


GPS tutorial

Image of component here.



A gps takes data collected from satellites and uses the data to triangulate the position of the user. At the very least it needs three satellites to display the user’s position. It is also recommended that it is used in open area such as a field or a rooftop.
you would also need to download the gps library from the adafruit site.

the gps shield takes the coordinates from from its system and sends the data to the arduino. The shield has an sd card slot to save points and the arduino will convert all that information and send it to the lcd screen which will have menu functions such as select a point save a point delete, etc. 

some issues ive been having with the sensor is that i cant seem to get it locate itself im assuming too much interference from the buildings but the data is reading like it is supposed to just cant cant a signal.



here is some of the code although its nothing there its just the set up for the gps to transmit the data to the arduino.
`// this sketch will allow you to bypass the Atmega chip
// and connect the GPS directly to the USB/Serial
// chip converter.
 
// Connect VIN to +5V
// Connect GND to Ground
// Connect GPS RX (data into GPS) to Digital 0
// Connect GPS TX (data out from GPS) to Digital 1
 
void setup() {}
void loop() {}

`



