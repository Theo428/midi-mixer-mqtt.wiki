# Setting up midi-mixer in Home Assistant
0. Have an instance of home assistant set up and running. I recommend using the pre-built raspberry pi image since it works out of the box and is easy to setup but if you want to do more complicated stuff with voice commands and all that it might be better to use an old computer as a server or something. I have been using the raspberry pi version on a raspberry pi 4 with no problems for almost a year now and it works great. The second option with a dedicated server is a little more difficult to manage since the addon store works a bit different but you could probably figure it out. Installation instructions and other details can be found here: [https://www.home-assistant.io/installation/raspberrypi/](https://www.home-assistant.io/installation/raspberrypi/).
1. Follow the instructions found here: [https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md) instructions to set up mqtt with home assistant making sure to have auto-discovery enabled (it should be by default)
2. Enter all of the settings required
    1. **Broker URL:** This is typically the same as the home assistant IP address/URL and the port is typically 1883 unless you change it.
    2. **Broker Username:** If you followed the guide above the username will be the username of one of your home assistant users.
    3. **Broker Password:** If you followed the guide above the username will be the password of the user used above.
    4. **EnableHome Assistant Discovery:** This should probably be enabled unless you want to dig into setting the device up yourself.
    5. **Device ID:** This will be used as the name of the device in Home Assistant as well as part of the mqtt paths.
3. enable the plugin and things should appear in Home Assistant as a device under the mqtt integration as shown below.
<p align="center">
    <img src="https://user-images.githubusercontent.com/25941577/157179473-d656685a-0978-4a72-8788-f1d3566f0870.png" width="1000">
</p>

Clicking on that device should look similar to what I have shown below:
<p align="center">
    <img src="https://user-images.githubusercontent.com/25941577/157179653-f4c1b454-d88c-429c-9f3e-81b070fc723c.png" width="800">
</p>

Buttons will not appear in the entity list. To verify that the showed up correctly you can click on "MQTT INFO" on the page shown above and they should be listed under triggers at the bottom like is shown below:
<p align="center">
    <img src="https://user-images.githubusercontent.com/25941577/157179874-619ff9ba-713a-429e-8537-92e8d6dfa822.png" width="800">
</p>
