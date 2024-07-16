### Configure MQTT

Navigate to settings

![Step one](images/setup-overlay-01.png)

Navigate to `Mqtt Config`

![Step two](images/setup-mqtt-01.png)

Navigate to `Add`

![Step three](images/setup-mqtt-02.png)

Enter your MQTT broker address and any other credentials

![Step four](images/setup-mqtt-03.png)

Enable the MQTT Client

![Step five](images/setup-mqtt-04.png)

**NOTE:** the default topic is: `tv/dashboard/command`

Explore the other settings and review the example MQTT scripts:

- [Show Tube](MQTT-script-send-tube)
- [Show Weather](MQTT-script-send-weather)
- [Show Time](MQTT-script-send-time)
- [Show Calendar](MQTT-script-send-today-calendar-events)

A layout to trigger the above scripts:
- [Layout](Layout-MQTT-script-buttons)

