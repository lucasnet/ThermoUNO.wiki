**ThermoUNO is a prototype and entry-level Arduino project for testing board capabilities.**

The goals of this project are these:
1) Read temperature and humidity values from the environment with a DHT11 sensor;
2) Send these values to a server (SaaS) via wireless, with an esp8266 module.

In deep, we're looking for understand these aspects:
1) Communication between Arduino and esp8266 module.  
What is the right way which Arduino and esp8266 can communicate themselves: serial communication or with an external library?
2) Communication between Arduino and SaaS Server.  
How Arduino can communicate with a REST service?



## Communication between Arduino and Esp8266
Arduino and Esp8266 can communicate in two different ways: with serial communication or with an external library. 
We'll not mention that particular scenario where Esp8266 acts a stand-alone webserver, without needs of Arduino.

There are several libraries that make communication between Arduino and esp8266, but we prefer use serial communication, so we'll follow this way.

Following esp8266 documentation, we can divide AT commands list in two separate parts: the communication configuration and the communication itself.

The communication configuration lists a series of AT commands needed for network and wifi configuration:
AT0: 
AT+CWLAP
AT+CDDED

