### Home Assistant Button Example
This is what a sample Automation Trigger from a button may look like in Home Assistant. `midi-mixer` will be the Device ID and under the `Trigger` Section there should be a dropdown list of triggers that will activate the automation.
![HA_Automation_Trigger](https://user-images.githubusercontent.com/25941577/156270678-f53c04cd-93f3-409b-b5e3-9ed099dd8c43.png)

### Home Assistant Fader Example
Here is an example yaml configuration for setting the brightness of a light using a fader. 
```yaml
alias: New Automation
description: ''
mode: single
trigger:
  - platform: state
    entity_id: sensor.midi_mixer_fader0 #replace midi_mixer_fader0 with the entity id of the Fader you want
condition: []
action:
  - service: light.turn_on
    entity_id: light.your_light_name_here
    data_template:
      brightness: "{{ states.sensor.midi_mixer_fader0.state|int }}" #replace midi_mixer_fader0 with the entity id of the Fader you want
```