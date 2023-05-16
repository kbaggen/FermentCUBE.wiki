SPINDELMATE and SPINDELMATE CLOUD can control Wifi SMart Plug for temperature control of your fermentation vessel. We support Shelly plug, Tasmota plug and then Sonoff of those there can be set "in DIY mode". Hence, you can control your heating agent and/or cooling system from SPINDELMATE CLOUD away from home.

These plug needs to be on same local network as the SPINDELMATE and hence, the logger will trigger the target plug by the following http command on the local network by pointing at the plugs local IP adress.

Currently tested:
Sonoff Basic R3, Shelly PLUG S (@admin), Shelly PLUS PLUG US and TASMOTA Martin Jerry Mini Smart Plug (@Frank Nobrega), Shelly 1, Shelly 1 PM, Shelly PRO 1, Shelly PRO 1 PM (@Per F. Sørensen).

Likely working (from specification/API):
Sonoff Mini, Sonof RFR3, and various Tasmota plugs.

You can test a Plug by following commands:
* Tasmota on --> http://192.168.1.xxx/cm?cmnd=Power%20on
* Tasmota off --> http://192.168.1.xxx/cm?cmnd=Power%20off
* Shelly on --> http://192.168.1.xxx/relay/0?turn=on
* Shelly off --> http://192.168.1.xxx/relay/0?turn=off

Sonoff need a json body, and hence, would need to be tested from Postman or similarly.

If you router allows to set static IP, you should do so as else the IP can change in the router after powerloss or the lease of IP runs out. Leavng the plug on all time should renew the lease in the router and hence lower this issue.

Assuming you have set up the Shelly Plug or Sonoff BASICR3 and can now control a light bulb/lamp by it from the respective apps, you should find the local IP adress of you Shelly Plug and include this in SPINDELMATE CLOUD under “TempControl”. For Sonoff you first need to upgrade it till firmware 3.5+ and then enter "DIY mode", see below for more.

![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/17fbaed7-bef2-4b9b-b919-9b2706fce9b5)

The hysteresis decides how much levage (over or under) target temperature is needed before the Plug should be turn on. Hence, this should ensure the Shelly Plugs trigger especially the cooler on/off just around the setpoint.

As soon as you have turn Temperature control on, you should be able to set the settemp at the main screeen:
![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/76da7819-a4b9-49e0-829e-5c7280c6367f)


### Setting up Shelly
1). Acces the AP and set your Wifi data for SSID and password.

2). When you able to control a lightbulb etc. in Shelly App (please see internet for guides on this), then find the local IP address.

3). Enter IP address in SPINDELMATE CLOUD.

For more info -> https://kb.shelly.cloud/knowledge-base/shelly-plug-s

### Setting up Sonoff (DIY mode)
1). Ensure the Sonoff BASICR3 is having frimware 3.5 or above in the Ewelink App (Sonoff app).

2). long pressing the pairing button for 7-8 seconds leads device to switch into Compatiable Pairing Mode (AP) which set the device as Access Point for the DIY mode.

3). A hotspot of the Access Point can be found in the name of ITEAD-XXXXXXX (password: 12345678), connect it!
![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/769007ef-1af0-4aeb-ae18-7ebe0948dfe4)


4). A web page for the configuration of WIFi network that the device will connected with is stored in DIY mode device which can be accessed by the URL of http://10.10.7.1/ as below shown, after configuring the SSID and Password, the device will reboot and connect with the WiFi network that just entered.
![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/2f9353b0-1f87-475a-9c26-20a12d3d3561)


With a successful WiFi network connection, the device will be blinking in this way as below shown. Device IP address appears in the router management dashboard.
![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/73d4fa6b-9767-4155-b0d2-6e8c451fbe03)


Wow, The device is under your control now!

5). Find the IP adress in ruther table or by using “Advance IP scanner.

6). Enter this IP in SPINDELMATE CLOUD under advance settings.

Please notice, after entering DIY mode you cannot acces the plug by Ewelink (Sonoff) App anymore.

For more info -> https://sonoff.ma/product-tutorials/diy-mode-to-control-the-sonoff-device-sonoff-marrakech-casablanca-agadir-tanger-rabat-maroc.html