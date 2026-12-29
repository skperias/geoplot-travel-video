# 🌍 Sen Travel Video Maker

A browser-based tool that transforms your Google Timeline JSON export into a cinematic, vertical MP4 travel map video—perfect for Instagram Reels, YouTube Shorts, or TikTok.

## ✨ Key Features

- **Automatic Path Routing**: Uses OSRM to snap your coordinates to actual roads for a realistic travel path.
- **3D Globe Visualization**: Beautiful 3D globe projection with terrain exaggeration and custom styling.
- **Privacy First**: Set a "Private Radius" to automatically hide all movements and locations near your home.
- **Smart Naming**: Automatically identifies cities and landmarks you visited using reverse geocoding.
- **Client-Side Rendering**: Your data stays in your browser. The video is encoded locally using the WebCodecs API.
- **Intelligent Caching**: Caches routed paths and place names in your browser's local database (IndexedDB) for lightning-fast re-renders and reduced API calls.
- **Self-Sustained**: No LLMs, no backend servers, no complex setup. Just a single HTML file.

## 🚀 How to Use

### 1. Get Your Data
1. **Primary Method (Android Phones)**: On Android phones, go to **Android Settings -> Location -> Timeline -> Location Services -> Timeline -> Export Timeline Data** to obtain your `Timeline.json`.
2. **Alternative Method (Google Takeout)**: Export your **Timeline JSON** from [Google Takeout](https://takeout.google.com/) (ensure you include Location History / Timeline data).

### 2. Run the Tool
1. Open `Sen_Travel_Video_Maker_Cached.html` in a modern web browser.
   - **Recommended**: Google Chrome or Microsoft Edge (required for the hardware video encoding support).
2. **Upload**: Click "Choose File" and select your Timeline JSON.
3. **Configure**:
   - **Seconds per destination**: How long the camera pauses at each major stop.
   - **Private radius (km)**: Distance around your home to ignore (for privacy).
   - **Year**: The specific year of travel you want to visualize.
   - **Quality**: Choose between **Fast (720p)** or **Full (1080p)**.
4. **Read File**: Click `1. Read file`. The tool will process your data and fetch road geometries.
5. **Review Names**: The tool will suggest names for the places you visited. You can edit these in the text boxes provided.
6. **Render**: Click `2. Make MP4`. 

### 3. Save Your Video
Once the rendering progress reaches 100%, a **"Save video"** link will appear. Click it to download your `.mp4` file.

## 🛠️ Technical Details

- **Core Stack**: Single HTML file using JavaScript and HTML5.
- **Mapping**: [MapLibre GL](https://maplibre.org/) (v5.6.0) with custom globe and terrain styles.
- **Routing**: [OSRM](http://project-osrm.org/) public router.
- **Geocoding**: [Photon](https://photon.komoot.io/) reverse geocoding.
- **Video Encoding**: WebCodecs API (`VideoEncoder`) & [mp4-muxer](https://github.com/omega-point/mp4-muxer).
- **Storage**: IndexedDB for caching API responses.

## 🔒 Privacy & Security

- **No Server Uploads**: Your JSON file is processed entirely within your browser. It is **never** uploaded to a server.
- **External API Calls**: The app makes requests to OSRM and Photon for routing and naming. These requests only send coordinates, not your personal identity.
- **Home Masking**: The "Private Radius" feature ensures your home vicinity is never rendered in the final video.

## 🌿 Versioning, Releases & Branch Protection

- **Versioning**: This repository follows **Semantic Versioning** (`vMAJOR.MINOR.PATCH`, current version: `v1.1.0`).
- **Branching & Protection**:
  - `main`: Protected production branch. Direct pushes are disabled; all changes must arrive via Merge Requests (MRs) from `develop` or release branches.
  - `develop`: Integration branch for new features and updates.
  - `release/*`: Release candidate branches for stabilizing versioned releases.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for complete instructions on branch protection setup, MR workflows, and release procedures.

## 📝 Future Enhancements

- [ ] Support for multiple years in a single video.
- [ ] Custom color themes for travel paths.
- [ ] Ability to upload a custom background music track.
- [ ] Integration with more diverse map styles.
