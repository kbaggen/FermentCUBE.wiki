SPINDELMATE and SPINDELMATE CLOUD can control Wifi SMart Plug for temperature control of your fermentation vessel. You can use Shelly plug and Tasmota Plug for heating and/or cooling (Sonoff DIY is also supported, but at present time not really avaivble). 

Hence, you can control your heating agent and/or cooling system from SPINDELMATE CLOUD away from home.

Currently we propose you buy "Athom - Tasmota Plug" as they is avaivble, very easy to set up (e.g. find IP adress) and shiped all over the globe. All plugs need to be on same local network as the logger and hence, the logger will trigger the plug by http command over the local network. The plug will be turned on for the "cycle" time you use for the logger + 60 secs and automatically turned off thereafter.

If you router allows to set static IP, you should do so as else the IP can change in the router after power loss or the lease of IP runs out, etc.

At time of writing the following plug has been proven to work:
* * Sonoff Basic R3
* * Shelly PLUG S
* * Shelly PLUS PLUG US
* * TASMOTA Martin Jerry Mini Smart Plug
* * Athom - Tasmota EU Plug V2
* * Shelly 1
* * Shelly 1 PM
* * Shelly PRO 1
* * Shelly PRO 1 PM


If you have issues in finding the IP please try use router table or "Advance IP scanner" to obtain it.

You can test a Plug by following commands:
* Tasmota on --> http://192.168.1.xxx/cm?cmnd=Power%20on
* Tasmota off --> http://192.168.1.xxx/cm?cmnd=Power%20off
* Shelly on --> http://192.168.1.xxx/relay/0?turn=on
* Shelly off --> http://192.168.1.xxx/relay/0?turn=off

Sonoff need a json body, and hence, would need to be tested from Postman or similarly.



Assuming you have set up the Shelly Plug or Sonoff BASICR3 and can now control a light bulb/lamp by it from the respective apps, you should find the local IP adress of you Shelly Plug and include this in SPINDELMATE CLOUD under “TempControl”. For Sonoff you first need to upgrade it till firmware 3.5+ and then enter "DIY mode", see below for more.

![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/17fbaed7-bef2-4b9b-b919-9b2706fce9b5)

The hysteresis decides how much levage (over or under) target temperature is needed before the Plug should be turn on. Hence, this should ensure the Shelly Plugs trigger especially the cooler on/off just around the setpoint.

As soon as you have turn Temperature control on, you should be able to set the settemp at the main screeen:
![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/76da7819-a4b9-49e0-829e-5c7280c6367f)


