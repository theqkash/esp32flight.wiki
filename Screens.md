# Screens

The display splits into the **flight list** on the left and a **view panel** on the right. The button in the header cycles the right panel through five views: flight card, map, radar, stats and retro radar. The gear icon opens [Settings](Settings).

## Flight list

![flight list with plane and ship modes](images/list-all.png)

Every aircraft within your radius, nearest first: airline logo, callsign (plus ticket-style flight number with a [FlightAware key](Integrations)), type code, altitude with a climb/descend arrow, speed and distance. The list shows the 40 nearest of up to 80 tracked.

- The type code is colored by aircraft class (airliner, light, helicopter, military, other), matching the marker colors on the map and radar.
- Watchlist hits, military and notable heavies are highlighted in gold.
- Tap a row to select that flight; the right panel follows the selection.
- With the [ship layer](Layers) on, a toggle above the list switches between **Planes**, **Ships** and **All**. The choice also decides what the radar and map draw.

By default the selection auto-cycles through flights every few seconds. Turn **Auto-cycle through flights** off in Settings to pin one flight and follow it, or turn **Always show nearest** on to keep the closest aircraft on the flight card.

With **Route on list and radar** on, each row also shows the origin and destination codes.

The header button cycles through the views; **Views in the header button cycle** in Settings leaves out the ones you never use, and the button icon always shows where the next press goes.

## Flight card

![flight card](images/flight-card.png)

The detail view for the selected flight:

- Airline name and logo, route with city names, country flags and local airport times (shown only when the airport is in a different timezone than yours)
- Progress bar with percent flown, distance to go, ETA and local arrival time
- Altitude, speed, vertical rate, distance, track and registration
- Squawk and ADS-B category, with emergencies called out loudly
- The **spotter line**: which way to look (compass direction and elevation above the horizon) and a flyover prediction ("passes you in ~3 min at 1.2 km")
- Aircraft photo from planespotters.net, with the photographer credited (airport-data.com as a fallback); tap it for full screen
- The **Map** button opens the full-screen route map

![aircraft photo](images/photo.png)

## Route map

![route map](images/route-map.png)

A full-screen map with the great-circle track between origin and destination, the aircraft's live position and its flight trail.

- **Swipe** to pan, **+/-** buttons to zoom. Zooming recenters on the aircraft.
- Works across the antimeridian and for any route length.
- Close with the X in the corner.

## Map view

![map view](images/map-view.png)

The route map embedded in the right panel: the selected flight's track scaled to fit, from a short domestic hop to a half-globe long-haul arc, with a compact flight card below (airline, route, progress, ETA). It follows the selection as the list auto-cycles, which makes it a pleasant "where is everyone going" mode. Tap the map to open the full-screen [route map](#route-map).

The world-scale views use a bundled NASA Blue Marble map, so they render even before any tiles arrive. The optional **rain radar** overlay (refreshed every 10 minutes) and **brighter map tiles** toggle live in [Settings](Settings).

### Map tiles

By default the maps use OpenStreetMap tiles restyled dark on the device. With a free key from carto.com/basemaps/apikey (**CARTO basemaps key**) you get CARTO's native dark and light styles, and **Custom tile URL template** points the maps at any 256 px `{z}/{x}/{y}` PNG server, shown as served. Tiles are cached in flash, so repeat views are instant.

## Radar view

![radar view](images/radar-view.png)

A classic range-ring radar on a real map of your area, north up, with runway strips of nearby airports. Aircraft appear as class-colored plane silhouettes with callsign labels; the selected flight also shows its route endpoints.

- Tap an aircraft to select it: a flight card opens at the bottom of the radar (callsign, type, route, altitude, speed). Tap the selected aircraft again to close it.
- The radar fills the whole screen with traffic, not only your radius: the range ring stays as a distance reference, and planes outside it can be tapped too. Lists, statistics, alerts and FlightAware still count only your radius.
- Airport tags (JHB, SIN...) are tappable and open an airport card.
- [Layers](Layers) draw here too: the ISS, weather balloons, ships and airspace outlines. Dense ship traffic collapses into green count badges (visible in the screenshot above, taken near the port of Rotterdam); zoom in with the +/- buttons and they resolve into individual ships.
- The ring radius follows your search radius and the ring scale is labeled at the bottom.

## Stats view

![session statistics](images/stats-view.png)

Session statistics since the last restart:

- New aircraft per hour (bar chart)
- Top airlines by sightings
- Records: fastest, farthest and highest aircraft, with unique aircraft count
- Current METAR from the nearest reporting airport, raw or decoded (see Settings), plus an optional [TAF forecast](Layers)
- [Winds aloft](Layers#winds-aloft) at about FL340 and, with aurora alerts on, the current K index, next to the hourly chart caption

## Retro view

![retro radar](images/retro-view.png)

A green CRT radar with a sweeping beam, afterglow blips and callsigns, because some things simply belong on a desk. Purely decorative, fully live. With **Map on retro radar** on, your area shows under the sweep: coastlines on CARTO tiles, a phosphor rendering of the map with OpenStreetMap or a custom tile server.

## Map screensaver (ambient mode)

![ambient screensaver](images/ambient-map.png)

After a configurable idle time (**Map screensaver after** in Settings, 0 disables it) the device switches to a calm full-screen mode: your observation circle on the map, every aircraft in range, a large clock and current weather. Tap any plane for its route; tap anywhere else to wake up.

- **Tap the clock** in the header to start the screensaver right away.
- **Labels on the sky screensaver** off leaves only the map and the planes, handy near a busy airport.
- **Screensaver only between** limits it to a time window; outside it the radar stays up, and a running screensaver closes when the window ends.
- Home Assistant (the **Start screensaver** button), `POST /api/input {"action":"screensaver"}` and physical buttons can start it too.

Two styles are available under **Screensaver style**:

- **Sky map**: the map-based mode above
- **Retro radar**: the CRT radar as a full-screen screensaver

![retro screensaver](images/ambient-retro.png)

## Ship details

![ships list](images/list-ships.png)

With the [AIS layer](Layers) active, ships get their own detail card: name, type, destination, speed and position, plus a marker on the map and radar. Clusters of ships collapse into count badges at low zoom.

## Track a flight

Follow one flight anywhere in the world, for example when family or a friend is on board. With a [push channel](Integrations) set up, you get a notification when it takes off and when it lands. Enter a callsign, registration or hex in the web panel (**Track a flight** card), on the device (Settings > Location) or with `POST /api/track`. While that flight is in the air, the list holds only it, the flight card shows its route and progress, and the header reads "Tracking ... km away". The screensaver stays off so the flight remains visible. Before take-off the header says it is not in the air yet and your own sky stays on screen. **Stop** brings everything back.

## Smooth motion and trails

Two optional switches in Settings > System (also in the web panel):

- **Smooth motion**: aircraft glide between data updates instead of jumping every 8 seconds, like on the big flight-tracking websites. The picture runs about 8 seconds behind live, which is the price of a smooth glide.
- **Trails**: the last ~15 minutes of every aircraft's path, colored by altitude (low = warm colors, high = cool), on the radar, the sky screensaver and the route map. The selected aircraft and its trail are highlighted.

## Wake-up mode

**Wake-up mode** in Settings > System keeps the screen dark until an aircraft comes within the **wake-up radius**, then lights it on the radar with that aircraft selected and its card open. A few seconds of grace stop it from flickering when a plane sits on the edge, and a tap on the dark screen wakes it without pressing anything underneath.
