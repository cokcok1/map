Calgary Traffic Information PWA v1.4.0
Upload all files for a new install. For this update, replace index.html, sw.js and manifest.webmanifest together.

Road alerts: official City of Calgary Events MapServer layers 0 (Construction Detours) and 1 (Traffic Incidents). Refreshed every 5 minutes while visible. Expired reports are excluded; upcoming reports are labelled Scheduled. Points show report locations, not road segment extents. Daily work schedules are not computed; consult report details and signs. Failed updates retain prior reports with an outdated-data warning. No road data is cached offline by the service worker.

🚧 = Roadworks / detour; red × = Closure classified by the source detour type; purple ! = Incident. Toggle each layer or tap Alerts for the list and fetch status. Tap a marker for details. Camera search filters cameras only.

PWA: HTTPS hosting required for installation. iPhone Safari > Share > Add to Home Screen. App shell can open offline after first successful load; map tiles and camera images need internet. No API key or build tools.

MapLibre GL JS 5.24.0: BSD-3-Clause; see MAPLIBRE-LICENSE.txt. Map: OpenStreetMap contributors. Cameras and road alerts: City of Calgary. Source links remain visible in the app.

3D: use the circular 3D button beside the north compass. It becomes 2D to return to the flat map. Zoom to street level to load nearby City of Calgary building footprints. Heights are rooftop elevation minus highest ground elevation: simplified extrusions, not full roof models or terrain. Only a bounded nearby area and up to 6000 shapes load per move. More buildings load when panning. Source: https://data.calgary.ca/Base-Maps/3D-Buildings-Citywide/cchr-krqg/about_data . Requires WebGL. Reset returns to 2D. Update index.html and sw.js.

V1.2.1: Roadworks/Incidents controls at map top. Building status flows immediately below camera status, above footer credits. Existing installs: replace index.html and sw.js.

V1.2.2: Roadworks markers now use 🚧. Closure × and incident ! are unchanged. Replace index.html and sw.js.

V1.3.0: Session building tile cache; new areas load with max 2 concurrent requests. Loaded source remains intact during panning, zoom-out and 2D toggle. Below zoom 14.8 buildings are hidden, not deleted. Cache bounded to 64 tiles, 24,000 feature references and 400,000 coordinate vertices; least-recent tiles outside the requested area are evicted first. Duplicate building IDs are merged. Cache ends when the app page reloads. No new controls. Update index.html and sw.js.


V1.4.0 — Optional location and updated app name
Use the location icon beneath the zoom controls. Location access is requested only after pressing the button. A blue dot and accuracy circle show the device-reported position; tracking follows movement while the app remains open. Drag the map to explore, then press the location button to resume following. Press again while following to stop. Reset removes the location control and its active watch, then returns to the full-city map. Availability and accuracy depend on device settings, browser permissions and HTTPS. Location coordinates are not saved by this app or sent to an application backend.

The App/PWA title is now Calgary Traffic Information; its short home-screen label remains Calgary Traffic. Existing home-screen labels may need removing/re-adding the shortcut if the OS does not refresh the label.

The service worker now limits Calgary's offline navigation cache to its own entry point, so Toronto and archived HTML pages cannot overwrite it.

