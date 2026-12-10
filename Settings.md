# Settings

Everything is configurable on the touchscreen: tap the **gear icon** in the header. The same settings (plus keyboard-friendly extras) live in the [Web Panel](Web-Panel) Settings tab. Fields marked *(restart)* apply after the automatic restart on Save; everything else applies immediately.

Five tabs: Network, Location, Filters, Integrations, System.

## Network

| Setting | What it does |
|---|---|
| Wi-Fi SSID | Pick from the scan list (2.4 GHz networks only) |
| Password | Network password |

If a connection fails, the status line tells you why (wrong password vs. network not found).

## Location

![location tab](images/settings-location.png)

| Setting | What it does |
|---|---|
| Auto location (IP) | Locate by public IP, usually city-accurate |
| City search | Type a city name, pick from results; also accepts airport codes (ICAO/IATA) to center exactly on an airport |
| Latitude / Longitude | Manual coordinates, for when you know exactly where you are |
| Search radius | 1 to 250 NM around the center; this is the radar circle |
| Track a flight + Track mode | A callsign, registration or hex to follow anywhere in the world; with Track mode on, the screen shows only that flight while it is in the air (see [Screens](Screens#track-a-flight)) |

City search understands native names ("München", "Warszawa") and searches in the device language.

## Filters

![filters tab](images/settings-filters.png)

**Traffic**

| Setting | What it does |
|---|---|
| Hide ground | Drop aircraft taxiing or parked (recommended near airports) |
| Airline only | Only aircraft with a recognized airline, hides most private traffic |
| Airport only (ICAO/IATA) | Only flights to or from one airport, with a Show only / Hide switch |
| Alt from / Alt to (ft) | Altitude band; 0 = no limit |

**Watchlist**

Comma-separated registration or callsign prefixes (e.g. `SP-LR,RCH,A388`); matches are highlighted in gold and push-notified. See [Integrations](Integrations#watchlist).

**Flyover alerts**

**Flyover alerts (CPA)**: a push a few minutes before an aircraft passes nearly overhead, with an **Interesting only / All aircraft** scope switch. Needs the ntfy topic from the Integrations tab.

**Aircraft classes**

Pick any mix of Airliner, Light, Helicopter, Military and Other. The class also colors the type code in the list and the markers on maps.

**Route on list and radar**: origin and destination codes on the list rows, city names in the tapped-aircraft bubble. Off by default.

**Window view only** with **From / To (degrees)** and **Min. elevation**: shows only the traffic you can see from a window. The sector runs clockwise from From to To (0 = north, 90 = east, 180 = south, 270 = west, and it may wrap through north); Min. elevation hides aircraft too low above the horizon to clear roofs and trees, with Earth curvature included. A west-facing window is roughly 200 to 340.

## Integrations

![integrations tab](images/settings-integrations.png)

The keyboard-heavy fields, covered in detail on the [Integrations](Integrations) page: ntfy.sh push topic, webhook URL, FlightAware key, local dump1090/readsb receiver URL with **Use local receiver** and **Plus internet sources** switches, MQTT broker, the two [layer](Layers) keys (openAIP, aisstream.io), an airplanes.live key for feeders, and the map tile source (CARTO key or a custom tile URL, see [Screens](Screens#map-tiles)). The FlightAware monthly call budget is set in the [Web Panel](Web-Panel).

## System

![system tab](images/settings-system.png)

**Appearance**

| Setting | What it does |
|---|---|
| Theme | 7 color themes |
| Language | English / Polski / Magyar |
| Units | Aviation (ft, kt) or Metric (m, km/h) |
| METAR | Raw or Decoded (plain-language wind, visibility, clouds) |
| Auto-cycle through flights | Off = pin and follow one flight |
| Always show nearest | The flight card follows the closest aircraft; a tap on another one shows it for 30 s |

**Screen**

| Setting | What it does |
|---|---|
| Night mode | Dimmed dark palette, manual hours (From/To) or Auto (sunset to sunrise, computed for your location) |
| Map screensaver after (min) | Idle minutes before [ambient mode](Screens#map-screensaver-ambient-mode), 0 = off |
| Screensaver style | Sky map or Retro radar |
| Screensaver only between + From/To | Allow the screensaver only inside these hours; it closes when the window ends |
| Smooth motion | Aircraft glide between updates (~8 s behind live) |
| Trails | ~15 min altitude-colored trails on radar, screensaver and route map (Filters tab) |
| Traffic on the whole map | On (default): radar and sky map show planes up to the screen edges; lists, alerts and stats still count your radius only. Off downloads less data (Filters tab) |
| Airport tags on maps | Tappable airport codes on the radar map and the sky screensaver, on by default (Filters tab) |
| Satellites you can see | Naked-eye satellites after dusk and pushes before ISS, Tiangong and Hubble passes, see [Layers](Layers#satellites-you-can-see) (Filters tab) |
| Aurora alerts | Push when the K index could bring the aurora to your horizon, see [Layers](Layers#aurora-alerts) (Filters tab) |
| Airspace on web panel map | Draws the airspace outlines on the web panel map too, on by default (Filters tab) |
| Airspace on screensaver | Draws them on the sky map screensaver as well, off by default (Filters tab) |
| Wake-up mode + radius | Screen stays dark until an aircraft comes within the radius |
| Labels on the sky screensaver | Off = map and planes only, no callsign labels; a tap still shows a plane's details |
| Views in the header button cycle | Tick the views the header button (and `next_view`/`prev_view`) visits; the others are skipped |
| Brighter map tiles | Lifts the dark basemap for readable street detail |
| Map on retro radar | Your map under the retro sweep |
| 12-hour clock (AM/PM) | 12 h clock everywhere a time is shown |
| Brightness control + slider | Master switch (off by default) and 5-100 % slider, on boards whose backlight can dim (7B, CrowPanel Advance, Tab5, JC8012P4A1, Guition, Sunton) |

**Layers** are described on their [own page](Layers): rain radar, airspace zones, ISS, weather balloons, ships, TAF, with the two API key fields.

**Web panel**

| Setting | What it does |
|---|---|
| Web panel password | HTTP Basic Auth for the panel and API; empty = open |

**Updates**

| Setting | What it does |
|---|---|
| Allow OTA updates (until restart) | Arms the OTA endpoint; re-locks on every restart. Applies immediately, do not tap Save, just close the settings. |

See [Updating](Updating) for the full update story.

## Notes

- **Save** restarts the device with the new configuration. Switches marked as immediate (OTA unlock, theme preview) work without saving.
- The full configuration can be [backed up and restored](Updating#settings-backup-and-restore) from the web panel.

## The on-screen keyboard

Letters, digits and every symbol a Wi-Fi password can contain: the **1#** key opens the symbols page, which since 0.4.8 includes `^`, `` ` ``, `|` and `~` as well.
