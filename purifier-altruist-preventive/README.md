## Preventive air purifier by Altruist Urban (smoke PM2.5 + dust PM10)

Starts your indoor air purifier from the Altruist Urban outside your window, before smoke or dust reaches the room. Most purifiers only react to PM2.5 measured inside, after the dust is already in. Desert dust is mostly coarse, so the blueprint also watches PM10.

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FPinoutLimited%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fpurifier-altruist-preventive%2Fpurifier-altruist-preventive.yaml)

> Link to the file:
> ```
> https://github.com/PinoutLimited/home-assistant-blueprints/blob/main/purifier-altruist-preventive/purifier-altruist-preventive.yaml
> ```

### Logic

The automation runs on every new reading of PM2.5 or PM10. Each reading is handled separately for its own pollutant (smoke for PM2.5, dust for PM10), using that pollutant's numbers. Rules are checked in this order and the first match wins:

1. **Heavy level.** If the reading crosses the heavy level from below (default PM2.5 50, PM10 100 µg/m³), the purifier goes to 100 % and, if a notification action is set, the phone gets "Smoke outside" or "Dust outside: close the windows" with the current value. This works day and night: heavy smoke or dust is worth waking up for.
2. **Threshold crossed.** If the reading crosses the start threshold from below, the purifier starts at once at the day speed (default 60 %) or the night speed (40 %). There is deliberately no "for N minutes" delay: a puff of smoke from a neighbour's fire lives about a minute, and by the time a delay passes, the smell is already inside. Default thresholds: PM2.5 15 by day and 25 at night; PM10 15 by day (the WHO annual guideline) and 30 at night. At night the threshold is higher so the purifier does not wake people over small changes.
3. **Fast rise (day only).** If the reading rises faster than the set rate (default PM2.5 4, PM10 6 µg/m³ per minute) and is already above the floor (default 10), the purifier starts at the day speed even below the threshold. The rate is the difference between this and the previous reading divided by the minutes between them; gaps longer than 5 minutes are ignored, so a sensor that was offline does not look like a sudden jump. At night fast rise is ignored, only the night threshold counts.
4. **Stop.** When PM2.5 has stayed below its clean level (default 8) **or** PM10 below its clean level (default 10) for the set time (default 8 minutes), the automation checks that **both** are clean right now and only then switches the purifier off. So dust keeps the purifier on even after the smoke is gone, and the other way round. The inertia is on the way down, not the way up.

All start rules fire only on a **crossing**, not on every reading above the threshold. If you switch the purifier off by hand, it stays off until the next rise, instead of coming back every minute.

Night is the window between the night start and end times (default 23:00–08:00) and may span midnight. An unknown or unavailable reading never starts or stops anything by itself, but the first valid reading after it counts as a crossing: after a restart or a sensor outage the purifier starts if the air is already above the threshold.

Mode is `queued` (up to 10), so PM2.5 and PM10 readings that arrive at the same moment are both handled in turn.

### Parameters and defaults

Smoke, PM2.5 (µg/m³):
- `pm25_on` = 15: start when the reading crosses this level by day.
- `pm25_night_on` = 25: the same at night.
- `pm25_rise` = 4 per minute: start by day when the reading grows at least this fast...
- `pm25_rise_floor` = 10: ...and is already above this level.
- `pm25_heavy` = 50: full speed and notification.
- `pm25_clear` = 8: counts as clean below this level.

Dust, PM10 (µg/m³):
- `pm10_on` = 15: start by day (WHO annual guideline).
- `pm10_night_on` = 30: start at night.
- `pm10_rise` = 6 per minute and `pm10_rise_floor` = 10: fast rise by day.
- `pm10_heavy` = 100: full speed and notification.
- `pm10_clear` = 10: counts as clean below this level.

Speed and time:
- `speed_day` = 60 %, `speed_night` = 40 %, heavy level always 100 %.
- `night_start` = 23:00, `night_end` = 08:00.
- `clear_minutes` = 8: how long a pollutant must stay clean before the stop check.
- Fast rise uses only two readings no more than 5 minutes apart (fixed).

Example with smoke by day: PM2.5 goes 9 → 12 in one minute → nothing (rise 3 per minute is below 4). 12 → 17 → the purifier starts at 60 % (crossed 15; the rise 5 per minute would also have started it). At night the same 12 → 17 does nothing: only crossing 25 counts.

Example with dust by day: PM10 goes 12 → 18 → the purifier starts at 60 %. PM10 goes 18 → 22 → nothing, it is already on and the level did not cross anything. PM10 goes 22 → 105 → 100 % and "Dust outside: close the windows". PM2.5 and PM10 then stay below 8 and 10 for 8 minutes → the purifier stops.

### Requirements

- Altruist Urban added through the Altruist integration (it gives the PM2.5 and PM10 sensors).
- An air purifier that Home Assistant sees as a fan with speed in percent, for example IKEA STARKVIND (Zigbee2MQTT or ZHA) or Xiaomi (Xiaomi Miio).
- For notifications, the Home Assistant app on your phone: enter its action, for example `notify.mobile_app_my_phone`.

### Tested

On a live Home Assistant with Altruist Urban on a veranda and IKEA STARKVIND through Zigbee2MQTT. The PM2.5 numbers are the ones tuned on that house against smoke smell; the PM10 part uses the same logic and was added in December 2026.
