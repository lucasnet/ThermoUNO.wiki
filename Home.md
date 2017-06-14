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
We'll not mention that particular scenario where Esp8266 acts a stand-alone webserver, without needs of Arduino, because it's not an interesting use case for us.

There are several libraries that make communication work between Arduino and esp8266, but we prefer use serial communication because it use only standard Arduino libraries.
We also know there is a little big problem between Arduino UNO board (our board) and serial ports: Arduino UNO has only one serial port, but we need two of these (one for pc communication, one for esp8266 communication). So we'll use a software serial to simulate the second serial port and to communicate with esp8266; we'll use the Serial port for communication between Pc and Arduino, and SoftwareSerial port for communication between Arduino and esp8266.

Following esp8266 documentation, we can divide AT commands list in two separate parts: the configuration commands and the communication commands.

The configuration commands are a series of AT commands needed for network and wifi configuration:
* AT+CWJAP_DEF: set WIFI SSID (i.e. "Telecom-xxxxxxx");
* AT+CWJAP_DEF: set WIFI password;
* AT+CIPSTA_DEF: set ip address (i.e. "192.168.1.100");
* AT+CIPSTA_DEF: set net mask (i.e. "255.255.255.0");
* AT+CIPSTA_DEF: set gateway (i.e. "192.168.1.1").

These commands send wireless and network parameters to esp8266. They are sent from Arduino to esp8266 directly without any particular software, only using Arduino serial console and esp8266 module connected to the board. So Arduino acts simply as a bridge between the module and the user (i.e. it reads from SoftwareSerial and it writes to Serial, it reads from Serial and it writes to SoftwareSerial).

PS. We supposed to know wifi ssid, so we don't need to discover wifi networks.

After we have configured wireless and network, we can start sending data on the net using esp8266 module, so it's time to discover communication commands:
* AT+CIPMUX=1: enables multiple connections;
* AT+CIPSTART=1, "TCP", server, port : connecting to "server" on "port" using TCP protocol;
* AT+CIPSEND=1, data: sending data;
* AT+CIPCLOSE=1: closing connection.

While "Cipmux" command must be used only one time, others must be used every time a transmission is needed (following classical pattern: connect to server, send data, close connection).





