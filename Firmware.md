The firmware written for this project can be found [here](https://github.com/PS9888-2020-Sensors/Firmware-HW3). Instructions on how to build and upload firmware into the ESP32 can be found [here](https://github.com/PS9888-2020-Sensors/Firmware-HW3/blob/master/building.md).

The firmware is written in C++ and built on V4.2 of the ESP-IDF, split into three key folders:
- `common`: component containing functions used by both the collector and node
- `collector`: project for firmware used by the collector (ie the device that goes onto the UAV)
- `node`: project for firmware used by the nodes (ie the devices that are on the ground)