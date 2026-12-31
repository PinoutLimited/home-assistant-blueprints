## Preventive air purifier by Altruist Urban (smoke PM2.5 + dust PM10)

Starts your indoor air purifier from the Altruist Urban outside your window, before smoke or dust reaches the room. Most purifiers only react to PM2.5 measured inside, after the dust is already in. Desert dust is mostly coarse, so the blueprint also watches PM10.

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FPinoutLimited%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fpurifier-altruist-preventive%2Fpurifier-altruist-preventive.yaml)

> Link to the file:
> ```
> https://github.com/PinoutLimited/home-assistant-blueprints/blob/main/purifier-altruist-preventive/purifier-altruist-preventive.yaml
> ```

![How the blueprint works](./media/purifier-altruist-preventive.png)

### TL;DR

The Altruist Urban outside your window starts the purifier inside before smoke or dust gets in.

- **Smoke, PM2.5:** start above 10, faster above 20, heavy above 30 µg/m³.
- **Dust, PM10:** start above 15, faster above 30, heavy above 50 µg/m³.
- **Speed** follows the worse of the two: 40 / 70 / 100 % by day, 20 / 40 / 60 % at night. The same levels day and night; at night it is only quieter.
- **Heavy:** recirculate hard through the purifier's filter, as fast as you can stand for noise, and a phone notification "keep the windows closed".
- **Fast rise** (PM2.5 faster than 4, PM10 faster than 6 µg/m³ per minute) goes straight to "faster", before the level is reached.
- **On the way down** the speed drops; the purifier stops when both PM2.5 and PM10 have been clean for 8 minutes.
- Every number is an input you can change.

### Logic

The automation runs on every new reading of PM2.5 or PM10 from the Urban outside.

**Three levels for each pollutant.** Each reading is placed on a level: 0 clean, 1 "start", 2 "faster", 3 "heavy". Smoke and dust have separate numbers. The purifier speed always follows the **worse** of the two: if PM2.5 is on level 1 and PM10 on level 2, the purifier runs at the level 2 speed.

1. **Level went up.** When a reading crosses a level boundary upwards, the purifier starts, or speeds up, to the speed of the current level. There is deliberately no "for N minutes" delay: a puff of smoke lives about a minute, and by the end of a delay the smell is already inside.
2. **Fast rise.** If a reading grows faster than the set rate and is already above the floor, the purifier goes straight to the "faster" speed, even before the start level is reached. The rate is the difference between this and the previous reading divided by the minutes between them; readings more than 11 minutes apart are not compared, so a sensor that was offline does not look like a jump.
3. **Heavy.** On the heavy level the purifier recirculates as hard as you can stand for noise (by day 100 %, at night 60 % by default), and if a notification action is set, the phone gets "Smoke outside" or "Dust outside: keep the windows closed" with the current value, once per crossing.
4. **Level went down.** If the purifier is running and a reading drops clearly below a level, at least 20 % under its boundary, the speed goes down to the level of the worse pollutant. The 20 % margin keeps the speed from jumping back and forth when a reading hovers around a boundary. It never switches off here.
5. **Stop.** When PM2.5 has stayed below its clean level or PM10 below its clean level for the set time, the automation checks that **both** are clean right now and only then switches the purifier off. The inertia is on the way down, not on the way up.

**Day and night use the same levels.** At night only the speed is lower, or, if your purifier has a night or sleep preset and you enter its name, that preset is used for "start" and "faster". "Heavy" always uses its own speed.

Rules 1–3 act on a change, not on every reading above a level: if you switch the purifier off by hand, it stays off until the next rise. The first valid reading after a restart or a sensor outage counts as a change, so then the purifier starts if the air is already dirty. Unknown or unavailable readings do nothing.

**Fog and humidity.** Optical dust sensors, Urban included, read too high in fog and very humid air. If you set the optional outdoor humidity sensor, a reading taken above the humidity limit (default 75 %) does not start or speed up the purifier; slowing down and stopping still work.

Mode is `queued` (up to 10), so PM2.5 and PM10 readings that arrive at the same moment are both handled in turn.

**Scale instead of steps (optional).** With `speed_curve` = Scale the speed changes smoothly instead of in three steps: the "start" speed at the start level, the "heavy" speed at the heavy level, and in proportion in between, by the worse of PM2.5 and PM10. The purifier starts at the start level as before and stops by the same "both clean" rule; between them it changes speed only when the target differs from the current speed by at least one speed step of the fan. Humidity blocks the start and speeding up, not slowing down. At night the night speeds are used and `night_preset` is ignored. The fast-rise rule is not used in this mode.

Scale works best with a smoothed reading, because a single-minute spike (a neighbour's grill, a passing truck) moves a scale as much as a real change. Create a Statistics helper for each Urban sensor (**Settings → Devices & services → Helpers → Statistics**, characteristic *median*, max age 5 minutes) and give those as the PM2.5 and PM10 inputs.

Example with PM10 start 15, heavy 60, day speeds start 10 % and heavy 100 %: a 5-minute median of 20 gives 20 %, 30 gives 40 %, 40 gives 60 %, 60 and above 100 %.

### Parameters and defaults

Smoke, PM2.5, µg/m³:
- `pm25_on` = 10: level 1, start.
- `pm25_mid` = 20: level 2, faster.
- `pm25_heavy` = 30: level 3, heavy.
- `pm25_rise` = 4 per minute and `pm25_rise_floor` = 5: fast rise above 5 goes straight to "faster".
- `pm25_clear` = 6: clean below this.

Dust, PM10, µg/m³:
- `pm10_on` = 15: level 1, start (WHO annual guideline).
- `pm10_mid` = 30: level 2, faster.
- `pm10_heavy` = 50: level 3, heavy.
- `pm10_rise` = 6 per minute and `pm10_rise_floor` = 10: fast rise.
- `pm10_clear` = 10: clean below this.

Speeds, %:
- By day: start 40, faster 70, heavy 100.
- At night (23:00–08:00 by default): start 20, faster 40, heavy 60; or `night_preset` for start and faster.
- `speed_curve` = Steps: Steps or Scale (see Logic).
- `clear_minutes` = 8: how long a pollutant must stay clean before the stop check.
- `humidity_sensor` (optional) and `humidity_max` = 75 %: above it readings do not start or speed up the purifier.

Examples by day:
- PM2.5 goes 8 → 11: start, 40 %. 11 → 22: faster, 70 %. 22 → 31: 100 % and "Smoke outside". 31 → 18: back to 40 %, unless PM10 is higher.
- PM10 goes 12 → 19 within a minute: rise 7 per minute above 10, straight to 70 %.
- PM2.5 below 6 and PM10 below 10 for 8 minutes: stop.

The same at night: PM2.5 8 → 11 starts at 20 %, 22 → 31 goes to 60 % and notifies.

### Requirements

- **Dust interval on Urban: 1 minute for a fast reaction.** Out of the box Urban updates dust every 5 minutes, so the purifier reacts up to 5 minutes later; with 1 minute it reacts within about a minute. The trade-off: at 60 seconds the dust sensor's laser and fan run about a third of the time instead of about 7 % at 5 minutes, so the sensor wears out sooner. The minimum is 30 seconds; we do not recommend it. The blueprint works with either interval.

- Altruist Urban added through the Altruist integration (it gives the PM2.5 and PM10 sensors).
- An air purifier that Home Assistant sees as a fan with speed in percent, for example IKEA STARKVIND (Zigbee2MQTT or ZHA) or Xiaomi (Xiaomi Miio).
- For notifications, the Home Assistant app on your phone: enter its action, for example `notify.mobile_app_my_phone`.

### Tested

On a live Home Assistant with Altruist Urban on a veranda and IKEA STARKVIND through Zigbee2MQTT. The preventive logic comes from an automation tuned by hand on that house against smoke smell; the levels for smoke and dust were set by the owner in December 2026.
