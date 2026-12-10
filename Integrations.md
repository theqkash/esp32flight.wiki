# Integrations

All optional, all configured in the web panel (Settings tab) or on the device (gear icon > **Integrations** tab; the watchlist and flyover alerts sit on the **Filters** tab). An empty field means the feature is off.

## Push notifications to your phone (ntfy.sh)

Free, no account needed.

1. Install the [ntfy](https://ntfy.sh) app (Android or iOS).
2. In the app, subscribe to a topic with a unique name you invent, e.g. `jans-esp32flight-8341`. Anyone who knows the name can read the topic, so make it non-obvious.
3. Enter the same name in **ntfy.sh topic** and save.

You get a push for:

- **Emergency squawks** (7500 hijack, 7600 radio failure, 7700 general emergency) within your radius
- **Watchlist aircraft** entering your radius
- **Flyovers**, with *Flyover alerts (CPA)* enabled: a heads-up a few minutes before an interesting aircraft passes nearly overhead, with distance and direction

## Home Assistant / MQTT

Enter your broker URI as **MQTT broker**, e.g. `mqtt://user:password@192.168.1.10:1883`. The device announces itself via MQTT discovery, so an "esp32flight" device appears in Home Assistant automatically. No YAML needed. It brings:

- sensors: nearest aircraft, nearest distance, aircraft count, session unique count, FlightAware calls this month and their estimated cost
- a **Screen** switch: turns the backlight off and on; off stays off (night schedule included) until a tap or "on"
- a **Start screensaver** button
- with brightness control enabled on a dimmable board: the backlight as a dimmable light

## FlightAware flight numbers and routes

By default flights show radio callsigns (`RYR638T`). A FlightAware AeroAPI key adds the commercial flight number (`FR4238`) next to it and uses the live origin and destination as an extra route source. FlightAware serves actual flight plans, so the routes for looked-up flights become authoritative.

Create a **Personal** key at [flightaware.com/aeroapi](https://www.flightaware.com/commercial/aeroapi/) and paste it into **FlightAware API key**.

> **Every AeroAPI call is billed, and a Personal account has no spending cap of its own.** Firmware before 0.4.7 could use up the free credit within days ([#37](https://github.com/theqkash/esp32flight/issues/37)). Use 0.4.7 or newer.

How the device keeps the bill in check since 0.4.7:

- Only the aircraft you are looking at is looked up: the selected one, or one of the three nearest airliners. At most one call a minute, never while the screen is dark, never while the Android app is in the background.
- **FlightAware calls per month** (web panel, default 900) is a hard budget. It survives restarts and is spread evenly over the month, so it cannot be used up in the first days.
- The web panel shows the calls made this month and the estimated cost (list price about $0.005 per call); Home Assistant gets both as sensors.
- A refused key (HTTP 401/403) pauses lookups for an hour, a rate limit (429) for ten minutes.

## Watchlist

Comma-separated registration or callsign prefixes in **Watchlist**, e.g. `SP-LR,RCH,A388`. Matching aircraft are highlighted in gold in the list and push-notified on entry. Military aircraft and notable heavies (A380, AN-124, C-17 and friends) are always highlighted, no entry needed.

## Webhook

On every alert (emergency, watchlist, flyover) the device POSTs

```json
{"source": "esp32flight", "title": "...", "message": "..."}
```

to the URL in **Webhook URL**. Point it at Node-RED, n8n, a Discord or Slack bridge, or your own endpoint.

## Local ADS-B receiver (dump1090 / readsb)

If you run your own receiver (an RTL-SDR dongle on a Raspberry Pi with dump1090, readsb, or any feeder image), point **Local receiver aircraft.json URL** at its JSON output, e.g.

```
http://192.168.1.50:8080/data/aircraft.json
```

The device then reads aircraft straight from your antenna instead of the internet APIs: faster updates, no rate limits, and it keeps working without internet. When the receiver is unreachable, the device falls back to the internet sources automatically and returns to the receiver when it comes back.

**Use local receiver** has three positions in the web panel: on, **on plus internet sources** (the receiver's aircraft are merged with the community networks; where both see the same aircraft, your antenna's record wins), and off (internet only, the URL is kept). On the device the same choice is the **Use local receiver** and **Plus internet sources** switches.

A bare host name like `http://adsbpi:8080/...` that your router's DNS does not know is retried as `adsbpi.local` over mDNS automatically. An IP address always works.

### Where is my aircraft.json?

Practically every feeder setup runs a dump1090-family decoder underneath, and that decoder serves the JSON we need. Find your receiver's IP (your router's client list, or the address you already use for its status page), then try these in a normal browser:

| Your setup | URL to try |
|---|---|
| Flightradar24 Pi24 image | `http://<ip>:8080/data/aircraft.json` |
| fr24feed installed on top of Raspbian | `http://<ip>:8080/data/aircraft.json` or `http://<ip>/dump1090/data/aircraft.json` |
| FlightAware PiAware / SkyAware | `http://<ip>:8080/data/aircraft.json` or `http://<ip>/skyaware/data/aircraft.json` |
| dump1090 / dump1090-mutability / readsb (your own) | `http://<ip>:8080/data/aircraft.json` |
| adsb.im / ADSB.lol images | `http://<ip>/tar1090/data/aircraft.json` |

You are looking for a page of raw JSON that starts with `{ "now": ...` and contains an `aircraft` array. When one of the URLs shows that, paste exactly that URL into **Local receiver aircraft.json URL** and save. The header status line shows when the device is feeding from your receiver.

Two things that do NOT work: the Flightradar24 feeder status page (`http://<ip>:8754`) serves its own format, not aircraft.json; and `flights.json` from that page is not it either. If none of the URLs answer, your dump1090 may have its web server disabled: on Pi24 it is on by default, elsewhere start the decoder with `--net`.

## airplanes.live key (feeders)

The device merges aircraft from adsb.lol and adsb.fi, which need no key. airplanes.live closed its open API in 2026 and now answers only requests carrying a key, which it gives to people who feed it with their own receiver. If you have one, paste it into **airplanes.live API key** (Integrations tab or web panel) and it becomes a third source. It is then asked at most every 15 seconds, inside its daily allowance for feeders. Without a key it is skipped.

## Physical buttons and knobs

Buttons and rotary encoders can drive the radar: on a cheap **PCF8574** or **MCP23017** I2C expander wired to the display's touch bus (ESP32-S3 boards), or on free GPIO pins where a board has them (Guition JC8048W550: 17 and 18). Configure them in the web panel, Settings tab, **Physical controls** card: pick the chip and address, then **Add mapping (learn)** and press the button or turn the knob, and pick an action.

Actions: `next_view`, `prev_view`, `next_ac`, `prev_ac`, `zoom_in`, `zoom_out`, `wake`, `list_planes`, `list_ships`, `list_all`, `toggle_rain`, `follow_toggle`, `alt_min_up`/`down`, `alt_max_up`/`down`, `brightness_up`/`down`, `screensaver`, `screen_off`, `screen_on`, `screen_toggle`, `track_toggle`.

The same actions work over HTTP for stream decks and automations: `POST /api/input {"action":"zoom_in"}` (see [HTTP API](HTTP-API)).
