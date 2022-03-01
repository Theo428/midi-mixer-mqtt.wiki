This wiki assumes a basic understanding of what MQTT is, how it works, and how it is set up in your system. If you would like to learn more bout it, I would suggest taking a look at some of the resources below. 

### External Resources/Tutorials
- [What is MQTT](https://mqtt.org/getting-started/).
- [Setting up MQTT in Home Assistant](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md)
- [Setting up MQTT in Openhab](https://www.openhab.org/addons/bindings/mqtt/)

If you are new to home automation/MQTT and are trying to choose a service to use to manage everything I would suggest Home Assistant. I have personally used both Openhab and Home Assistant and overall home assistant has been way easier to use and much more polished. If you really want to get into things Openhab may be more capable but I think that for 99% of things home assistant will do just fine especially with node-red installed.

# What does the plugin do?
The plugin provides MQTT access to reading Fader values, receiving button events, and reading/setting Indicator values. All topics use the base `midi-mixer/{uniqueID}` where "uniqueID" is pulled from the settings tab in midi-mixer.

## Groups
Groups are grouped together using the name `Fader + {Group Number}`.
### Faders
**State Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}`

### Mute Buttons
**State Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}MuteButton`

### Assign Buttons
**State Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}AssignButton`

### Indicators
Indicators have a second topic that they are subscribed to which is `{state topic} + /set`. This topic listens for a number between 0 and 255 indicating the brightness of the Indicator for indicators that have a brightness value(only peak and volume indicators accept this at the moment), or "ON/OFF". If the topic receives the "ON" Keyword and the light is off it will set the brightness of the indicator to 100% or 255. Receiving "OFF" sets the light brightness to 0. Whenever a message is received the value will be posted to the command topic indicating that it was received.

  #### Assign
**State Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}AssignIndicator`  
**Command Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}AssignIndicator/set`  

  #### Mute
**State Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}MuteIndicator`  
**Command Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}MuteIndicator/set`  

  #### Peak
**State Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}PeakIndicator`  
**Command Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}PeakIndicator/set`  

  #### Volume
**State Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}VolumeIndicator`  
**Command Topic:** `midi-mixer/{uniqueID}/Fader{Group Number}VolumeIndicator/set`  

## Buttons
Extra Buttons are published using the same trigger as the buttons published for Groups.
**State Topic:** `midi-mixer/{uniqueID}/Button{Button Number}`