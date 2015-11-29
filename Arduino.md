## Sensors
Two LM35 are used to measure the temperature, one inside and one outside the building. LM35 is an inexpensive temperature sensor produced by Texas Instruments. It is able to measure the temperature in the range of [-55, 150] C°. The sensor takes a 5V as an input and outputs a voltage proportional to the observed temperature.

![Outdoor Thermometer](http://i.imgur.com/6uMmMiw.jpg?2 "Outdoor thermometer and its cover")

## Ethernet Shield

An Ethernet Shield has been used to provide internet connection and, therefore, to make possible saving data on a cloud infrastructure. The Ethernet library allows to use the Ethernet Shield. The library allows to open and to connect to a socket. It doesn't provide more functionalities than _open_, _read_, _write_ C functions
![Ethernet Shileld](http://i.imgur.com/AIb6ic5.jpg?1)
## Code 
A big constraint for Arduino sketch (that's how Arduino's programs are called) is memory, code is limited to 35KB (Flash), stack and data memory is limited to 2KB (SRAM). Therefore is crucial to reduce memory footprint. 

Smart Thermometer uses three arduino libraries 
* Ethernet
* CircularArray
* Thermometer

The first library is included in the standard library and allows to connect the Arduino board to the internet.
CircularArray is a library we wrote to store a given amount of measurement and not to waste memory. Thermometer library is an helper library to read data form the LM35 sensor.

Arduino programs are built using two main function _setup_ and _loop_. The first one has to be used to  setup all the components and the latter has to be used to perform operation. 

- In the _setup_ function Serial port and Ethernet library are initialized. CircularArray and Thermometer classes are statically allocated.

- in the _loop_ function is where all the logic of the sketch is.
Every time _loop_ is called temperatures are read from the two sensors and stored in the circular arrays.
Data are sent to the server every five seconds (thanks to a timer). 

Temperature data is not directly sent to Parse.com, because of the limited computing power of the Arduino board that is not able to do HTTPS, but it is sent to a "proxy" web server (hosted on IBM Bluemix) that forwards the data to Parse.com