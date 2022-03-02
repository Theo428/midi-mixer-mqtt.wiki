# Home Assistant Discovery
Home Assistant discovery works by publishing a configuration to a specific topic. For now, the plugin assumes that the MQTT broker is set up as default and the discovery topic is `homeassistant/`.

## Discovery Topics
## Groups
Each group creates 1 sensor for the Fader value, 2 automation triggers for the mute and assign buttons, and 4 lights for the mute, assign, peak, and volume indicators.
### Faders
**Discovery Topic:** `homeassistant/sensor/{uniqueID}/Fader{Group Number}/config`

### Mute Buttons
**Discovery Topic:** `homeassistant/device_automation/{uniqueID}/Fader{Group Number}MuteButton/config`

### Assign Buttons
**Discovery Topic:** `homeassistant/device_automation/{uniqueID}/Fader{Group Number}AssignButton/config`

### Indicators
  #### Assign
**Discovery Topic:** `homeassistant/light/{uniqueID}/Fader{Group Number}AssignIndicator/config`

  #### Mute
**Discovery Topic:** `homeassistant/light/{uniqueID}/Fader{Group Number}MuteIndicator/config`

  #### Peak
**Discovery Topic:** `homeassistant/light/{uniqueID}/Fader{Group Number}PeakIndicator/config`

  #### Volume
**Discovery Topic:** `homeassistant/light/{uniqueID}/Fader{Group Number}VolumeIndicator/config`

## Buttons
**Discovery Topic:** `homeassistant/device_automation/{uniqueID}/Button{Button Number}AssignIndicator/config`

## Device Confiurations

### Fader Config
```json
{
  "availability": [
    {
      "topic": "midi-mixer/{uniqueID}/state"
    }
  ],
  "device": {
    "identifiers": [
      "{uniqueID}"
    ],
    "name": "{uniqueID}"
  },
  "name": "{uniqueID}  Fader{Group Number}",
  "state_topic": "{State Topic}",
  "unique_id": "{uniqueID}Fader{Group Number}"
}
```

### Button Config
All buttons use the same config with `{Button Name}` being what was used in the 
```json
{
  "automation_type": "trigger",
  "topic": "{state topic}",
  "type": "button_short_press",
  "subtype": "{Button Name}",
  "device": {
    "identifiers": [
      "{uniqueID}"
    ],
    "name": "{uniqueID}"
  }
}
```

### Indicator Config
Indicators use 2 different configs depending on whether it has dimming capability with `{Indicator Name}` being the name used in the state topic
#### Non-Dimmable
```json
{
  "availability": [
    {
      "topic": "midi-mixer/{uniqueID}/state"
    }
  ],
  "device": {
    "identifiers": [
      "{uniqueID}"
    ],
    "name": "{uniqueID}"
  },
  "name": "{uniqueID}  {Indicator Name}",
  "command_topic": "{Command Topic}",
  "state_topic": "{State Topic}",
  "unique_id": "{uniqueID}{Indicator Name}"
}
```

#### Dimmable
```json
{
  "availability": [
    {
      "topic": "midi-mixer/{uniqueID}/state"
    }
  ],
  "device": {
    "identifiers": [
      "{uniqueID}"
    ],
    "name": "{uniqueID}"
  },
  "name": "{uniqueID}  {Indicator Name}",
  "command_topic": "{Command Topic}",
  "brightness_command_topic": "{Command Topic}",
  "state_topic": "{State Topic}",
  "unique_id": "{uniqueID}{Indicator Name}"
}
```