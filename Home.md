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

## Main Menu

When you browse to http://m-link/ or equivalent you are presented with a menu.

![M-Link Home Menu](./images/m-link-home.png)

This presents you with various options outlined below.

## Drive

The drive screen is where you go to drive your robot.

![M-Link Drive Screen with onscreen joystick and flipper](images/m-link-drive.png)

By default the drive screen has a single dynamic joystick - it appears when you first touch the screen and drag. In this default setup the stick drives output channels 1 and 2 and is designed for a 2 wheel robot with a dual ESC that supports mixing (e.g. BBB Dual Antweight ESC).

The menu button in the top right returns to the Main Menu.

![M-Link Back Button](./images/m-link-back.png)

## Layout Editor

Use the Layout editor screen to customise your drive screen.

![M-Link Layout Editor Screen Flipper Preset Loaded](images/m-link-layout.png)

The layout editor has 3 panels. On a desktop browser they will be arranged as shown. On a mobile browser they will be stacked. Layout editing is doable on a phone, but using a laptop or desktop computer is much easier if you are making complex changes.

The top left panel is a miniature version of the Drive screen. This can be used to test out the changes you are making while editing.

The right hand panel (or middle panel on mobile) is where the controls on your drive screen are defined.

The bottom left panel is a mixing matrix and its main use for most users is to reverse or scale individual channels. Find the 1 in the row or column of the channel you want to reverse and change it to -1 to reverse that channel. Enter a smaller number e.g. 0.5 or -0.25 to scale the output down. If there are multiple non-zero numbers in a row that output will be a mix of values taken from multiple controls on your drive screen.

See [[Advanced Layout Editing]] for more information on the Layout Editor.

For most users you can scroll the right hand panel to the bottom and choose from several prefixes setup for common robot designs.

![List of M-Link Layout Presets](./images/m-link-presets.png)

* **Default Settings** - Restore the default single Dynamic Joystick setup.
* **Last Saved Settings** - Revert to the last saved setup undoing any unsaved changes.
* **Preset: Simple** - Same as the default settings.
* **Preset: Mixing** - Like simple, but with onboard mixing (e.g. if using separate ESCs).
* **Preset: Two Stick** - Two static joysticks, one for left/right and one for forward/backwards, with a button in the middle for a servo on channel 3.
* **Preset: Flipper** - Like Simple, but with a button to drive a servo for a flipper or lifter on channel 3.
* **Preset: Slider** - Like Simple, but with a slider for controlling a servo on channel 3. The slider does not return to centre when released.

After choosing a preset or changing any settings, press save to store the settings on your board so they will be available next time you turn it on.

## Settings

The setting screen lets you configure the WiFi settings for your board.

![M-Link Lite Settings Screen](./images/m-link-settings.png)

- **Bot Name** - defines the display name for your robot that shows up on the home screen.
- **M-Link SSID/Hostname** - defines the WiFi SSID and Hostname for your robot. This changes the name of your robot's built in access point and also the URL you will need to point your browser at to access the robot. Change this to something memorable.
- **M-Link Password** - defines the WiFi password for your robot. Be sure to change this and remember what you changed it to to avoid needing to perform a factory reset.
- **Connect to SSID** - enter the SSID of your home WiFi Access Point here if you would like the robot to join your home WiFi network for easier access.
- **Password** - enter the password if your home WiFi Access Point here so it can join your home WiFi.

The **Update Settings** password saves any settings you have changed, but you will need to press **Reboot** or power the board off and on again for any WiFi related settings to take effect.

## File Manager

Allows uploading custom HTML or other files that the built in webserver will serve. This lets you perform more advanced customisation. See the [M-Link Lite GitHub](https://github.com/mooped/m-link-lite) for more information on this.

The settings from the Layout Editor are also visible here as layout.json.

## Information

Contains some basic information and a link to this wiki.