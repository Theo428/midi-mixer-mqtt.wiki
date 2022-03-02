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