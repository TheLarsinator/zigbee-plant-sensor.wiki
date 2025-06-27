The goal was to limit the amount of custom PCB work required, by using commonly available breakout modules. In addition to the electronics, a casing has also be designed to make the device "look pretty".

# Electronics

Required parts to create 1 device:
- Custom PCB (Part of this repository)
- XIAO ESP32-C6
- AHT30 breakout module
    - Can be subsituted for a BME280 if a barometer is desired
- BH1750 breakout module
- HW390 capacitive moisture sensor
- 2x 200k Ohm resistors
- 2x 4 pin female header
- 2x 7 pin female header
- 2 pin screw terminal
- JST-PH female SMD connector
- LiPo battery with JST-PH connector (I use [this](https://www.kjell.com/no/produkter/elektro-og-verktoy/elektronikk/utviklerkit/arduino/arduino-tilbehor/luxorparts-li-po-batteri-37-v-med-kontakt-1200-mah-p87924?utm_source=google&utm_medium=cpc&utm_campaign=NO%20%7C%20UP%20%2D%20PM%20%7C%20Standard%20Shopping&gad_source=1&gad_campaignid=22408336754&gbraid=0AAAAADcA9cwSsVdVY3-c_zMYl5YBUjPP6&gclid=Cj0KCQjwlrvBBhDnARIsAHEQgOTxmvMeDbw0Wd1paJ639T4glH6r-rYMUwSAXwGE7Fnmn12A9cEwYLIaAo7JEALw_wcB))

## Mechanical Hardware
The current casing can be 3D printed using the STLs in the 3d-prints folder. I have succesfully printed these in PETG, however the casing is hard to assemble without breaking. The design has to be improved. Known issues:

- Lid is hard to attach as the lips on the casing are fragile
- The PCB cannot be angled enough with the PCB through the slit to slide onto the sticks

![](https://github.com/TheLarsinator/zigbee-plant-sensor/blob/main/docs/images/cad-assembly.png?raw=true)
