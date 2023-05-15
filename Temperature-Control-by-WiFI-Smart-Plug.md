iBLOPPER CLOUD and iBLOPPER ver. 4.1 onwards can control a pair of [Shelly Plugs](https://shelly.cloud/products/shelly-plug-s-smart-home-automation-device/) and/or [Sonoff BASIC R3](https://itead.cc/product/sonoff-basicr3-wifi-diy-smart-switch/) in DIY mode to control your heating agent and/or cooling system.

These Plugs needs to be on same local network as the iBLOPPER and hence, the iBLOPPER will trigger the target plug by the following http command on the local network by pointing at the plugs local IP adress.

If you router allows to set static IP, you should do so as else the IP can change in the router after powerloss or the lease of IP runs out. Leavng the plug on all time should renew the lease in the router and hence lower this issue.

Assuming you have set up the Shelly Plug or Sonoff BASICR3 and can now control a light bulb/lamp by it from the respective apps, you should find the local IP adress of you Shelly Plug and include this in iBLOPPER CLOUD under “Advance Settings”. For Sonoff BASICR3 you first need to upgrade it till firmware 3.5+ and then enter DIY mode, see below for more.


The hysteresis decides how much levage (over or under) target temperature is needed before the Shelly Plug should be turn on. Hence, this should ensure the Shelly Plugs trigger especially the cooler on/off just around the setpoint.

As soon as you have turn Temperature control on, you should be able to set the settemp at the main screeen:


Setting up Shelly
1). Acces the AP and set your Wifi data for SSID and password.

2). When you able to control a lightbulb etc in Shelly App, then find the local IP address.

3). Enter IP address in iBLOPPER CLOUD.

For more info -> https://kb.shelly.cloud/knowledge-base/shelly-plug-s

Setting up Sonoff BASICR3 in DIY mode!
1). Ensure the Sonoff BASICR3 is having frimware 3.5 or above in the Ewelink App (Sonoff app).

2). long pressing the pairing button for 7-8 seconds leads device to switch into Compatiable Pairing Mode (AP) which set the device as Access Point for the DIY mode.

3). A hotspot of the Access Point can be found in the name of ITEAD-XXXXXXX (password: 12345678), connect it!


4). A web page for the configuration of WIFi network that the device will connected with is stored in DIY mode device which can be accessed by the URL of http://10.10.7.1/ as below shown, after configuring the SSID and Password, the device will reboot and connect with the WiFi network that just entered.


With a successful WiFi network connection, the device will be blinking in this way as below shown. Device IP address appears in the router management dashboard.


Wow, The device is under your control now!

5). Find the IP adress in ruther table or by using “Advance IP scanner.

6). Enter this IP in iBLOPPER CLOUD under advance settings.

Please notice, after entering DIY mode you cannot acces the plug by Ewelink (Sonoff) App anymore.

For more info -> https://sonoff.ma/product-tutorials/diy-mode-to-control-the-sonoff-device-sonoff-marrakech-casablanca-agadir-tanger-rabat-maroc.html