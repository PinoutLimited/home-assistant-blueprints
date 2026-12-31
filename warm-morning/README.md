## Warm morning (alpha): heat a room before you wake up

> **Alpha, a test version.** It passed simulated tests with Home Assistant 2026.10 but has not yet been confirmed with a real air conditioner. Watch the first mornings yourself. Settings may still change.

Heats a room with your air conditioner so that it is warm when the alarm rings, and starts as late as possible. It uses the temperature in the room, for example from an Altruist Insight, and optionally the temperature outside, for example from an Altruist Urban. If the room will be warm enough anyway, nothing is switched on.

> Link to the file:
> ```
> https://github.com/PinoutLimited/home-assistant-blueprints/blob/main/warm-morning/warm-morning.yaml
> ```

### Before you start

1. **Create a Toggle helper** in Settings > Devices & services > Helpers, one for each room. The automation keeps it on while it is heating. This is how it knows to switch the air conditioner off after a Home Assistant restart. Do not use the helper for anything else.
2. **Check that the air conditioner has the `heat` mode** in Home Assistant.
3. **Check the light on your Insight.** The light may warm the temperature sensor, and then the room looks warmer than it is. How much has not been measured. What to do depends on the firmware:
   - **R_2026-12:** for a bedroom, choose Local > Settings > LEDs > LED mode > Off. In the default Alerts mode the light comes on when CO₂ reaches 1000 ppm, also at night, and the night hours do not turn it off. With Off you lose the light warning about high CO₂. The CO₂ readings stay on the device page and in Home Assistant.
   - **R-INS_2026-11.02:** the light is off during the night hours, 00:00 to 06:00 by default. Extend them to your wake-up time.

### How it works

Every 5 minutes the automation:

1. **Finds the next wake-up time:** the time and days you set, or the next alarm on your phone.
2. **Predicts the room temperature at that time.** With an outdoor sensor it works out how much the room will cool by then. Without one it uses the temperature right now.
3. **Works out when to start:** the missing degrees divided by the warm-up speed. It starts at least 10 minutes and at most 90 minutes before the wake-up time. If less than half a degree is missing, it does not start.
4. **Stops** when the room is half a degree above the target, or 15 minutes after the wake-up time, whichever comes first.

Example: the room is at 19, the target is 21, and the air conditioner adds 2 degrees per hour. Heating starts an hour before the wake-up time.

It heats **once per morning**. If you switch the air conditioner off or to another mode, the automation leaves it alone until the next day. If the air conditioner is already on, it is not touched.

It does not start when:

- the room sensor is unavailable. If the sensor is lost for more than about 5 minutes during heating, heating stops; a single missed reading does not stop it;
- it is at least 18 °C outside;
- nobody is home, vacation mode is on, or the window is open, if you set these sensors. Heating also stops if any of this happens while it runs.

### Settings to check first

- **Warm-up speed**, 2 degrees per hour by default. To measure it, note the room temperature on a cold morning, heat for an hour, and note it again. The difference is your number.
- **Cooling time constant**, 100 hours by default. That suits a flat that loses about a degree overnight. For a house that cools quickly, try 30.
- **Temperature on the air conditioner**, 26 by default, while the room target is 21. An air conditioner measures warm air near the ceiling and slows down early. At 24 the air it blows can still feel cool.
- **Room sensor correction.** If the sensor shows 1 degree too much, enter -1.
- **Fan modes.** Enter the names from the `fan_modes` attribute of your air conditioner. The quiet mode is used from the start. The stronger one is used only in the last 10 minutes, if the room is still more than half a degree too cold.

**Home Assistant in °F:** set the room target to 70, the air conditioner to 79, the outdoor limit to 64 and the warm-up speed to 3.6.

### Good to know

- **Phone alarm:** this needs the "Next alarm" sensor of the Home Assistant app for Android. After the alarm rings, the sensor moves to the next alarm, so heating stops at the next 5-minute check and not 15 minutes later.
- **Water heater:** if you get up when the water heater starts, enter that time as the wake-up time.
- **Outdoor sensor in the sun:** it reads too high by day. Night and early morning readings are fine.
- **Restart in the morning:** if Home Assistant restarts while heating, the air conditioner is switched off. After a restart within the last 90 minutes before the wake-up time, nothing is heated until the next day.
- **Infrared control:** Home Assistant cannot see whether the air conditioner received the command. Check the first morning yourself.
