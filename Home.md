# M-Link Lite

M-Link Lite is a receiver designed as a low cost way to get started in combat robotics. Based on the ESP8266 microcontroller it acts as a WiFi access point and lets you can connect to and control your robot through your mobile phone (or laptop).

M-Link Lite can control up to 6 standard radio control devices - electronic speed controllers for driving motors, or servos for lifers, flippers, or waggle sticks.

## Getting Started

M-Link Lite will always present a WiFi access point for you to connect to, but can also be setup to join your home wireless network which can be more convenient.

To connect, search for access points and look for one named m-link-XXXXXX where XXXXXX matches the label on your board. This will be unique for each device and contain numbers 0-9 and letters a-f (which may be useful to know if the label is hard to read). The default password for the access point is `password` and it is recommended to change this as soon as you can. The built in access point will only allow a single connection to prevent anyone else from connecting to your robot while you are driving it.

On most mobile devices you will need to disable Mobile Data or they will determine that the M-Link access point does not provide access to the internet and refuse to use it.

Once you are connected to board's access point you can point your browser at any of the following URLs:

* http://m-link/ (simplest)
* http://m-link.local/ (if the above doesn't work)
* http://m-link-XXXXXX/ (if multiple M-Link devices are on the network).
* http://192.168.4.1 (if access by hostname is not working - current mobile versions of Firefox seem to have issues with mDNS)
* Potentially any URL (even simpler, if your device supports wildcard DNS properly)

If you configure a different SSID/Hostname in the device settings the name of the access point and the name you need to browse to will change accordingly.

If you change the password and later forget it, you can turn the device on and hold the button for 6 seconds to perform a factory reset. This will return all settings to their defaults. Make sure you mount the board in your robot such that the button does not get pushed by accident!