Welcome to the AWTRIX wiki!

# Control
To configure and control AWTRIX this is currently only possible via UDP. (A web server is planned)
Send a broadcast to port 52829 with the following commands:

**[FUNCTION]%[PARAMETER]**

**settings%get**            ATRIX sends the current settings stored in the EEPROM

**setting%restore**         resets all settings in the EEPROM

**setting%[JSON]**;          Change all or individual settings (further information will follow)


**gol%on**;                  launches Game of Life
**gol%off**;                 finished Game of life


**pet%on**;                  Launches virtual pet
**pet%off**;                 terminates virtual pet


**mood%[0-3]**;              changes the emotion of the virtual pet


**bri%[0-255]**;             changes the brightness


**text%[STRING]**;           Scrolls the custom text


**color%[HEX]**;             changes the color of the text


**screen%[HEX]**;            Displays all pixels in any color

