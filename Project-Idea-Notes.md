# Note these are copied from the original Projects

Mainly using this as a dumping ground for ideas right now that I'm reorganizing.


## LiFi based proof of ownership extension

This would allow the device to send a long string securely to a mobile device and prove that you physically possess the device. There are some example apps out there for working with LiFi on Android and there is a couple Arduino libraries for sending data but they seem simplistic at the moment. Further digging is needed but this is very much a case of over engineering

## Refactoring of WiFi Provision and setup options

* [ ] S2 will be wifi only
* [ ] Will need extra configuration options
* [ ] Local console provision script for testing setup?
* [ ] How to add a reset firmware button press
* [ ] Some kind of user feedback via LED's for status and resetting firmware

## Capacitive button for refresh

Hook up a GPIO to a conductive strip and see if that's enough to make a refresh button out of. If so then it's worth adding that as a button for refreshing the display and putting it on a timer to refresh it again after a couple minutes. Guard against pushing it too often to prevent breaking the e-ink

## Device Support E-Ink display

This will likely be a huge effort to add as getting the device on there is moderate complexity but getting the graphics libraries setup is probably high complexity.

Lvgl did most of the graphic library, translate driver for support and the are utter examples of ppl using it for eink displays

## Make the display prettier

Right now it's something that really can only be loved by a developer. See how hard it would be to make that something a bit nicer looking.

https://learn.adafruit.com/adafruit-eink-display-breakouts/drawing-bitmaps
Worth testing out if we can draw a bitmap on there. If so that's icons AND data logging to SD card capabilities

## SHTC3 Command Handlers

* [ ] Able to get / set sensor params via protobuf commands over MQTT
