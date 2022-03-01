# Settings

## Broker URL:Port
This is the ip/url and port of the MQTT broker that you are using. Be sure to include the `mqtt://` in the beginning to ensure it finds the host.

## Broker Username
The username of the MQTT broker that you want to use. (If there is no authentication presumably you can leave this blank but I haven't tested it yet.)

## Broker Password
The password for the MQTT broker that you want to use. (If there is no authentication presumably you can leave this blank but I haven't tested it yet.)

## Diable Home Assistant Discovery
Populating this will stop the plugin from sending out the Home Assistant auto-discovery config if you would prefer to [maunally confiure](#mqtt-topics) it or are not using Home Assistant.

## Device ID
This is a unique identifier that will be used to identify different devices if there are multiple on the network. (defaults to `midi-mixer` if left blank)

## Number of Groups to Create
This is the number of groups that the plugin will create to keep from clogging the group list too badly.

## Number of Buttons to Create
This is the number of buttons that the plugin will create to keep from clogging the button list too badly. (WIP)

## Remove All Home Assistant Devices
This button will set all entity configurations to NULL thus removing the device and all entities from Home Assistant. Be Careful!
