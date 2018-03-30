**ThermoUNO is a prototype and entry-level Arduino project for testing board capabilities.**

The goals of this project are these:
1) Read temperature and humidity values from the environment with a DHT11 sensor;
2) Send these values to a server (SaaS) via wireless, with an esp8266 module.

In deep, we're looking for understand these aspects:
1) Communication between Arduino and esp8266 module.
2) Communication between Arduino and SaaS Server.



## Communication between Arduino and Esp8266
Arduino and Esp8266 can communicate in two different ways: with serial communication or with an external library. 
We'll not mention that particular scenario where Esp8266 acts a stand-alone webserver, without needs of Arduino, because it's not an interesting use case for us.

There are several libraries that make communication works between Arduino and esp8266, but we prefer use serial communication because it uses only standard Arduino libraries.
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

While "Cipmux" command must be used only one time in life, others must be used every time a transmission is needed (following classical pattern: connect to server, send data, close connection).
If you don't need multiple connections, don't use CIPMUX command, it's not necessary (it's set to 0 by default). In commands above you don't use first parameter (the "1" that means "connection identifier"): no multiple connections, no need to specify the connection id.

Following theory, a tipical communication pattern is like this:
* Opening a connection to "server" on "port" using TCP protocol (AT+CIPSTART = "TCP", server, port);
* Sending length of the information (number of bytes) we're going to send (AT+CIPSEND='length');
* Sending data (packets in a string format)
* Closing the connection (AT+CIPCLOSE)
In every step above, esp8266 responds with a keyword telling us if process is working fine, or not. Typically these keywords are: OK (it says all process works fine) and ERROR (it says there was an error inside process, and an addon message tells something more us about what's happened). A particular respond follows CIPSEND message: esp8266 responds with a ">" character, it means esp8266 is waiting for raw data.


## Communication between Arduino and Saas server
When you understand how Arduino and esp8266 communicate themselves, you can go over to make a request for the world wide web.

When we write "make a request" we mean two entities communicating thmeselves: a client "makes a request" to a server. In our scenario the client is a system "Arduino+esp8266", and the server is a particular server, a Saas server, exposing many services (APIs in REST/Soap formats). The server exposes a particular service (the HUB service) dedicated for requests coming from devices: it's a classical Http web service following REST pattern and implementing Get and Post methods.

Http request on a Get method is a request for reading data from Saas: this is not an interesting request for us, because we need to "send" data, not to receive them. Http request on a Post method is a request for sending data to Saas, and this is what we need, so let's go inside.

A typical Http request with Post method is a request like this: 

`POST <SERVICE_HUB>/<DEVICE_ID> HTTP/1.1`

`DeviceName: <DEVICE_HOST>`

`Content-Type: application/x-www-form-urlencoded;charset=UTF-8`

`Content-Length: <DATA_LENGTH>`

`<<POST_DATA>>`

First line specifies destination url, with an information about http protocol used (1.1, in this case). Destination url follows Rest url-specification: `<resource>/<id>`, where "resource" is the Hub Service and the "id" is sender device id. 
<br>Second line is a custom one and specifies the name of sender device. We will see later why we use it.
<br>Third line is a typical http protocol line, and it says that we'll send data in a classical "form" and we'll use UTF-8 enconding in sending data.
<br>Fourth line also is a typical http protocol line, and it specifies length of "post" data. "post" data are raw data we'll send in this request.
<br>Last part of request is "post data" or raw data: "what" we are sending in this request. So what are we sending? we are sending three informations: 1) a temperature value, 2) an humidity value, 3) a timestamp. These data are encoded in this way: `timestamp=<value>&T=<value>&H=<value>`.
