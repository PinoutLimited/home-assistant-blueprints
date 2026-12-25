## Preventive air purifier by Altruist Urban (smoke PM2.5 + dust PM10)

Starts your indoor air purifier from the Altruist Urban outside your window, before smoke or dust reaches the room. Most purifiers only react to PM2.5 measured inside, after the dust is already in. Desert dust is mostly coarse, so the blueprint also watches PM10.

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FPinoutLimited%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fpurifier-altruist-preventive%2Fpurifier-altruist-preventive.yaml)

> Link to the file:
> ```
> https://github.com/PinoutLimited/home-assistant-blueprints/blob/main/purifier-altruist-preventive/purifier-altruist-preventive.yaml
> ```

### What it does

For smoke (PM2.5) and for dust (PM10), with separate numbers:

- **Crosses the threshold:** the purifier starts at once, with no delay. A puff of smoke lives about a minute.
- **Rises fast:** the purifier starts even below the threshold, by day only.
- **Heavy smoke or dust:** full speed and a notification "Close the windows".
- **At night:** only the threshold counts, set higher, and the speed is lower.
- **Stops** only when both PM2.5 and PM10 have stayed low for a while.

It acts when a level crosses a threshold, not on every reading: if you switch the purifier off by hand, it stays off until the next rise.

### Default numbers, µg/m³

- PM2.5: start above 15, or rising faster than 4 per minute above 10; at night above 25; heavy above 50; clean below 8.
- PM10: start above 15 (the WHO annual guideline), or rising faster than 6 per minute above 10; at night above 30; heavy above 100; clean below 10.
- Speed 60 % by day, 40 % at night (23:00–08:00); stop after 8 clean minutes.

### Requirements

- Altruist Urban added through the Altruist integration (it gives the PM2.5 and PM10 sensors).
- An air purifier that Home Assistant sees as a fan with speed in percent, for example IKEA STARKVIND (Zigbee2MQTT or ZHA) or Xiaomi (Xiaomi Miio).
- For notifications, the Home Assistant app on your phone: enter its action, for example `notify.mobile_app_my_phone`.

### Tested

On a live Home Assistant with Altruist Urban on a veranda and IKEA STARKVIND through Zigbee2MQTT. The PM2.5 numbers are the ones tuned on that house against smoke smell; the PM10 part uses the same logic and was added in December 2026.
