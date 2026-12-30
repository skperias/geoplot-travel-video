# 🌍 Sen Travel & Activity Video Makers

Two standalone, browser-based tools that turn location history into vertical MP4 map videos for Instagram Reels, YouTube Shorts, or TikTok.

Each HTML file is **fully independent**: download it, open it directly in a desktop browser, and use it. There is no build step, no backend, and no cross-link or shared file dependency between the two pages.

## 📥 Download & Share

Clicking these links downloads the standalone HTML file directly (no ZIP, no source-code view):

- **Long Travels**: [`Sen_Travel_Video_Maker.html`](https://github.com/skperias/geoplot-travel-video/releases/latest/download/Sen_Travel_Video_Maker.html)
- **Walk, Run & Cycle**: [`Sen_Walk_Run_Cycle_Video_Maker.html`](https://github.com/skperias/geoplot-travel-video/releases/latest/download/Sen_Walk_Run_Cycle_Video_Maker.html)

Open the downloaded file in desktop Chrome or Edge. All versions and the combined ZIP are on the [Releases page](https://github.com/skperias/geoplot-travel-video/releases/latest).

## 📦 The Two Pages

### 1. Long Travels — `Sen_Travel_Video_Maker.html`

Turns a Google Timeline JSON export into a cinematic globe video of longer-distance travel: **motor bike, bus, car, train, subway/tram, and flight**.

- **Automatic road routing**: uses OSRM to snap driving/bus/motorcycle segments to roads. Train, subway/tram, and flight legs are shown as dashed estimated lines.
- **3D globe visualization**: MapLibre GL globe projection with terrain exaggeration and custom styling.
- **Google Maps route map**: **Download route map (Google Maps KML)** exports every route as a separate colored line (plus destination markers) in a KML file. Import the KML into Google My Maps (`google.com/maps/d`) or open it in Google Earth to zoom and inspect each trip independently. It runs as a separate action and does not require rendering the MP4 first.
- **Smart naming**: identifies cities and landmarks via Photon reverse geocoding, with editable names before rendering.
- **Privacy first**: the private radius hides the home area; configurable from 3 km to 20 km.
- **Intelligent caching**: routed paths and place names are cached in IndexedDB for fast re-renders and fewer API calls.
- **Client-side video encoding**: encoded locally with WebCodecs and mp4-muxer.

**How to use**

1. Get `Timeline.json` from **Android Settings → Location → Timeline → Location Services → Timeline → Export Timeline Data**, or from Google Takeout.
2. Open `Sen_Travel_Video_Maker.html` in desktop Chrome or Edge.
3. Choose the file, pick the **From month / To month** range, set seconds per stop and private radius, and choose quality.
4. Click **Read file**, review/edit destination names, then click **Make MP4**.
5. When rendering reaches 100%, click **Save video** to download `long_travels.mp4`.
6. To explore the routes instead, click **Download route map (Google Maps KML)**, then import `long_travels_routes.kml` into Google My Maps or open it in Google Earth.

### 2. Walk, Run & Cycle — `Sen_Walk_Run_Cycle_Video_Maker.html`

Turns daily walking, running, and cycling history into a vertical activity summary video.

- **Street-level basemap**: uses a light inline OpenFreeMap vector basemap (roads, footpaths, buildings, labels) instead of terrain shading.
- **Street-following walk/run/cycle routes**: sparse Google Timeline activity points are routed through FOSSGIS OSRM using the foot profile for walking/running and the bike profile for cycling, so lines follow footpaths and cycleways. Dashed lines mark activities that could not be routed. GPX/TCX/CSV tracks already contain dense recorded points and are drawn as recorded.
- **Google Maps route map**: **Download route map (Google Maps KML)** exports every activity route as a separate colored line (plus destination markers) in a KML file. Import the KML into Google My Maps (`google.com/maps/d`) or open it in Google Earth to zoom and inspect each activity independently. It runs as a separate action and does not require rendering the MP4 first.
- **Google Timeline input**: `Timeline.json` filtered to `WALKING`, `RUNNING`, and `CYCLING` activity segments. The Date Range controls filter the timeline.
- **Strava / track file input**: an individual activity exported as **GPX**, **TCX**, or a **CSV** with `latitude` and `longitude` columns. If a CSV has a header, the column names are detected; headerless `lat,lon` files also work.
- **Not parsed directly**: FIT, GZ, and ZIP archives. Export an individual GPX/TCX activity from Strava instead of uploading the full account archive.
- **Destinations**: clustered within a 30 m destination diameter, with Photon place names that can be edited before rendering.
- **Privacy radius**: configurable from 50 m to 1000 m. For Google Timeline it masks the home area; for Strava/GPX files it masks the area around the first track point.
- **Client-side video encoding**: encoded locally with WebCodecs and mp4-muxer.

**How to use**

1. Open `Sen_Walk_Run_Cycle_Video_Maker.html` in desktop Chrome or Edge.
2. Select **Google Timeline** or **Strava / track file** and pick the matching file.
3. For Google Timeline, choose the From/To month range. For GPX/TCX/CSV, the date range is not used.
4. Set seconds per stop, private radius, and quality, then click **Read file**.
5. Review/edit destination names, click **Make MP4**, and click **Save video** to download `walk_run_history.mp4`.
6. To explore the routes instead, click **Download route map (Google Maps KML)**, then import `walk_run_routes.kml` into Google My Maps or open it in Google Earth.

## 🛠️ Technical Details

- **Core stack**: standalone HTML + inline JavaScript/CSS, no build step, no server.
- **Mapping**: [MapLibre GL](https://maplibre.org/) v5.6.0. Long Travels uses globe projection and terrain styling (tiles from OpenFreeMap; terrain from Mapzen/AWS Terrain Tiles). Walk/Run/Cycle uses an inline light OpenFreeMap vector style. Both maps are initialized synchronously without waiting for remote style JSON, so file loading works even if map tile CDNs are slow or blocked.
- **Routing**: [OSRM](http://project-osrm.org/) for Long Travels driving segments; [FOSSGIS OSRM](https://routing.openstreetmap.de/) foot/bike profiles for walking, running, and cycling.
- **Geocoding**: [Photon](https://photon.komoot.io/) reverse geocoding for place names.
- **Video encoding**: WebCodecs API (`VideoEncoder`) and [mp4-muxer](https://github.com/omega-point/mp4-muxer) v5.2.1.
- **Storage**: IndexedDB caches API responses. Long Travels caches OSRM routes and Photon names; Walk/Run/Cycle caches OSRM foot/bike routes and Photon names. Cache entries expire after 30 days.
- **Mobile performance**: Timeline JSON reading, parsing, and segment processing run in a background Web Worker so the page stays responsive and uses an extra CPU core; parse stages are shown in the status bar. Routing/geocoding remain rate-limited external API calls.
- **Security hardening**: CDN scripts and styles are pinned with Subresource Integrity (SRI), and each page enforces a Content-Security-Policy restricting scripts and network destinations.

## 🔒 Privacy & Security

- **No file uploads**: input files are processed entirely in your browser and are never sent to a server.
- **External API calls**: the apps request map tiles, OSRM/FOSSGIS routes, and Photon place names. These requests send coordinates but no personal identity.
- **Home masking**: the private radius keeps the home vicinity (or the start point for Strava tracks) out of the rendered video; hidden points are also excluded from routing and reverse-geocoding requests (map tile requests still reveal the viewed region).
- **Local cache**: routed paths and place names stay in browser IndexedDB for up to 30 days. Use **Clear saved roads/cache** to delete them immediately.
- **Input limits**: files over 100 MB, tracks over 250,000 points, more than 1,000 trips/activities, 300 named destinations, or videos longer than 15 minutes are rejected to protect browser stability.
- **Internet required at runtime**: map tiles, terrain, and the CDN-hosted libraries are fetched over the network even though the HTML file is local.

## 🌿 Versioning, Releases & Branches

- **Versioning**: Semantic Versioning (`MAJOR.MINOR.PATCH`), current version **v1.3.2**.
- **Branches**:
  - `main`: protected production branch; changes arrive via Pull Requests from `develop` or release branches.
  - `develop`: protected integration branch; feature work arrives via Pull Requests.
  - `feature/<name>`: individual features or fixes, merged into `develop` via PR.
  - `release/vX.Y.Z`: release candidate branches, merged into `main` and re-merged back into `develop`.
- **Release publishing**: pushing a `vX.Y.Z` tag triggers `.github/workflows/release.yml`, which creates a ZIP containing both standalone HTML files and the README, attaches the ZIP plus each standalone HTML file to the GitHub Release, and keeps the direct download links above pointing at the latest assets.
- **CI**: `.github/workflows/ci.yml` checks HTML structure, matching app versions, and that each page remains standalone (no cross-links).

See [CONTRIBUTING.md](CONTRIBUTING.md) for branch protection setup, PR workflow, and release procedures.

## 📝 Future Enhancements

- [ ] Support for multiple years in a single video.
- [ ] Custom color themes for travel paths.
- [ ] Ability to upload a custom background music track.
- [ ] Integration with more diverse map styles.
