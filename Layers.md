# Layers

Optional extra objects on the radar, map and list. All of them live in device Settings under **Layers and extra objects** (System tab, scroll down) or in the web panel. Two need a free API key from you; the rest just work.

## Rain radar (RainViewer)

A live precipitation overlay on the map views and the ambient screensaver. No key needed. Great for watching a storm front push your traffic around.

## ISS on the radar

The International Space Station appears as its own marker whenever its ground track crosses your area, with altitude and speed that make everything else look parked. Its position is computed on the device from CelesTrak orbit data refreshed twice a day (wheretheiss.at as a fallback), no key needed.

## Weather balloons (SondeHub)

Radiosondes from the SondeHub community network: weather balloons rising through your airspace, with callsign, altitude and climb rate. They show up as balloon markers (class color "other"). No key needed.

If you have ever wondered what that slow blip climbing through FL60 was, it was probably one of these.

## Ships (AIS)

Live ships from AIS, with a full detail card: name, ship type, destination, speed and position. Ships get their own list mode (**Planes / Ships / All** toggle above the list) and cluster into count badges at low zoom.

Needs a free key from [aisstream.io](https://aisstream.io): create an account, generate a key, paste it into **aisstream.io API key**. Coverage depends on the community receiver network; coastal areas and busy rivers work best. Inland with no waterways nearby you will simply see nothing, that is normal.

## Airspace zones (openAIP)

CTR, TMA, restricted and danger area outlines drawn on the radar when it shows the map background, around your position and a bit beyond the radar range. Controlled airspace carries its class (`CTR D`, `TMA C`, US Class B shows as `CTR B`). Outlines come from openAIP's map tiles, so they work in every country, the US included, and also show neighbours' zones that reach over your area. They are downloaded once and kept in the device's memory, so a restart does not fetch them again; a new download happens only when you move more than 25 km, change the key or widen the radius, and once a month. The web panel map draws them too (hover an outline for its name), and so can the sky screensaver; both have their own switch.

Needs a free key from [openaip.net](https://www.openaip.net): register, create an API key, paste it into **openAIP API key**.

## TAF airport forecast

Adds the TAF (terminal aerodrome forecast) of your nearest reporting airport to the stats view, next to the current METAR. The METAR itself is always on and can be shown raw or decoded (Settings > System > METAR).

## Satellites you can see

After dusk, sunlit satellites low enough to catch the sunlight while your sky is dark are often bright enough to see with the naked eye. With **Satellites you can see** on, the device downloads CelesTrak's "visual" set (about 150 of the brightest objects: the ISS, Tiangong, Hubble, old rocket bodies) twice a day and computes their positions itself with the SGP4 orbit model. The radar then shows the highest one above 10 degrees, with its direction and how many others are up (for example `Satellite: SL-16 (rocket stage) 24° NW +3 more`; most of the brightest objects up there are spent upper stages of old rockets).

A few minutes before a pass of the ISS, Tiangong or Hubble that climbs above 25 degrees in a dark sky, you get a push (ntfy/webhook) and an on-screen note with the time, where it appears and where it is highest. No key needed. Off by default.

## Aurora alerts

With **Aurora alerts** on, the device follows the planetary K index from NOAA's Space Weather Prediction Center and works out the Kp at which the aurora could reach your horizon, from your geomagnetic latitude (about Kp 5 in southern Scandinavia, 7 to 8 in Poland or Germany). When the index gets there after dark, you get a push. The current Kp is on the stats view. Near the equator it simply never fires. No key needed. Off by default.

## Winds aloft

The stats view shows the wind at the 250 hPa level, roughly FL340 where airliners cruise, for example `Wind FL340 295°/44 kt`. It explains why flights heading east are so much faster than the ones going west. It comes with the weather the header already fetches from Open-Meteo, so it costs nothing extra and is always on.

## Where each layer appears

| Layer | Radar | Map view | List | Screensaver | Web panel map |
|---|---|---|---|---|---|
| Rain radar | | yes | | yes | |
| ISS | yes | yes | | yes | yes |
| Balloons | yes | yes | | yes | yes |
| Ships | yes | yes | own mode | yes | yes |
| Airspaces | map background | | | switch (off by default) | switch (on by default) |
| TAF | stats view | | | | |
| Satellites | status line | | | | panel header |
| Aurora (Kp) | stats view | | | | panel header |
| Winds aloft | stats view | | | | panel header |
