## ### ThermoUNO is a prototype and entry-level Arduino project for testing board capabilities.

## ### The goals of this project are these:
## ### 1) read temperature and humidity values from the environment with a DHT11 sensor;
## ### 2) send these values to a server (SaaS) via wireless, with an esp8266 module.

## In deep, we're looking for understand these aspects:
## 1) Communication between Arduino and esp8266 module.
## what is the right way which Arduino and esp8266 can communicate themselves?
## Serial communication? with an external library?

## 2) Communication between Arduino and SaaS Server.
## How Arduino can communicate with a REST service?
### Arduino hasn't a time clock inside itself. So what's the better solution between the follows: 
### a) Every X seconds, Arduino sends data to SaaS (X is a number of seconds decided by Arduino internal clock).   
### b) Arduino waits a request from Saas and it makes a response containing data. 

### The main problem is "direction" of data: from Arduino to SaaS, or from SaaS to Arduino?

### This choice will be much important, because it decides the roadmap of project.
