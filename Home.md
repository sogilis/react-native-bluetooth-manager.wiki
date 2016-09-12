#React Native Bluetooth

React native module work with bluetooth lte devices.

##TODO:

###IOS:
* clean connections 
* characteristic discovery 
* characteristic read, write, notify
* multiple connects, disconnects from devices at same time

###Android:
* Concurrency
* Don't use address as an id?

###Both:
* Ensure all callbacks are related to the right service/device/whatever...
* Make it clear that scan API is BLE only for now
* Descriptors
* Non-BLE discovery

##Example app
* Characteristic discovery screen

##Known Bugs:

###Example app

* If you leave the device discovery screen while discovery is still in progress, a setstate call is made on the unmounted component. Possible problem with unsubscribe?
