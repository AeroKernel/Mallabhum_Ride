# 🛺 Bishnupur Ride: Toto & Taxi Simulator

A single-file 3D browser driving simulator set in **Bishnupur, West Bengal, India**. Hop into a classic electric **Toto** or a yellow petrol **Taxi**, weave through real OpenStreetMap-derived streets, pick up passengers with Bengali dialogue, dodge traffic jams at Boltola More, wait at the railway crossing, and watch out for the traffic police!

> **Developed by [@techy.akash\_](https://www.instagram.com/techy.akash_/) & Astra 6.3**

---

## ✨ Features

* **Real Bishnupur Road Network** — 315 nodes and 328 road segments (\~14.94 km) derived from OpenStreetMap data, complete with Rashmancha, Jor Bangla, Jor Mandir, Lalbandh, Poka Bandh, Railway Station, Temple Market, and more.
* **Two Playable Vehicles**

  | Vehicle | Power | Top Speed | Handling | Plate |
  | :--- | :--- | :--- | :--- | :--- |
  | **Toto** | Electric (Battery) | 42 km/h | Tighter turning, quick city agility | `WB 68 T 2031` |
  | **Taxi** | Petrol (Fuel) | 79 km/h | Higher top speed, smoother curves | `WB 68 A 1974` |
* **Passenger Missions & Bengali Dialogue** — Stop in green pickup rings to board passengers, follow the gold trail to their destination, and earn fares (`₹20 + distance`) plus bonuses for safe driving (`+₹15`) and beating the timer (`+₹10`). Passengers speak in Bengali using the Web Speech API (`bn-IN`).
* **Living Town Simulation**
  * **48 AI Traffic Vehicles** — Totos, taxis, motorbikes, cars, and buses with junction smoothing and collision avoidance.
  * **Boltola More Traffic Jam** — Periodic congestion with ambient honking.
  * **Railway Level Crossing** — Animated closing gates and a passing train every 68 seconds.
  * **Service Stations** — Stop at any of the 6 blue `+` stations to recharge your Toto battery or refuel your Taxi.
* **Traffic Police & Challan System** — Repeated collisions or reckless off-road driving trigger a police chase with flashing lights and siren. Getting caught results in a challan fine and a warning in Bengali.
* **Day / Evening & Rain Weather** — Toggle between bright daylight, warm evening (with streetlamps and headlights), and rainy weather (with reduced steering grip and fog) from the pause menu.
* **Interactive Radar & Town Map** — Click the minimap (or press `M`) to view the full map of Bishnupur and manually select a pickup stop.
* **Zero-Dependency, Single-File Build** — Everything (Three.js r160, embedded Barlow fonts, OpenStreetMap road data, procedural 3D models, Web Audio synthesizer) is bundled inside a single HTML file.
* **Adaptive Rendering + CPU Fallback** — Automatically scales WebGL resolution to maintain smooth performance (45–58 FPS target) and includes a custom depth-buffered CPU Canvas renderer if WebGL is unavailable.

---

## 🎮 Controls

| Action | Keyboard | Touchscreen |
| :--- | :--- | :--- |
| **Accelerate** | `W` or `↑` | **GAS** button |
| **Brake / Reverse** | `S` or `↓` | **BRAKE / REV** button |
| **Steer Left / Right** | `A` / `D` or `←` / `→` | **❮** / **❯** buttons |
| **Handbrake / Stop** | `Space` | Release GAS / hold Brake |
| **Horn** | `H` | Horn button |
| **Open Town Map** | `M` | Tap the radar minimap |
| **Pause Menu** | `Esc` or `P` | Pause button (top-right) |

---

## 🗺️ Landmarks & Stops

Players can pick up and drop off passengers across **12 mapped stops**:

* Rashmancha
* Temple Market
* Jor Bangla
* Lalbandh
* Boltola More
* Railway Station
* Poka Bandh
* College Road
* Station Road
* Town Centre
* Jor Mandir
* Stone Gateway

> **Note:** *Boltola More* is a provisional name for a junction near `(X: 2541, Z: 2287)`. Market names, service stops, crossings, buildings, and train schedules are gameplay approximations and **must not be used for real-world navigation**.

---

## 🚀 Getting Started

No installation, build step, or server is required.

1. Download or clone this repository.
2. Open `Bishnupur-Ride (1).html` (or rename it to `index.html`) in any modern browser (Chrome, Edge, Firefox, Safari).
3. Enter your player name, click **START GAME**, choose **Toto** or **Taxi**, and hit **PLAY**.

### Deploying with GitHub Pages

1. Rename `Bishnupur-Ride (1).html` to `index.html` in the root of your repository.
2. Go to **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch** → `main` → `/ (root)`.
4. Save and open the generated GitHub Pages URL to play directly in the browser.

---

## 🛠️ Tech Stack

* **3D Engine:** [Three.js](https://www.google.com/search?q=https%3A%2F%2Fthreejs.org%2F) r160 (bundled inline, WebGL2/WebGL)
* **Fallback Renderer:** Custom depth-buffered 2D Canvas CPU rasterizer
* **Audio:** Web Audio API (procedural engine hum, electric motor whine, horns, police siren) & Web Speech API (`bn-IN`)
* **UI & Typography:** Vanilla HTML/CSS/JS with embedded **Barlow** & **Barlow Condensed** fonts (Base64 TTF)
* **Map Data:** Derived from [OpenStreetMap](https://www.google.com/search?q=https%3A%2F%2Fwww.openstreetmap.org%2F) (`bbox=87.292,23.046,87.355,23.089`)

---

## 📜 Credits & Licenses

* **Game Development:** [@techy.akash\_](https://www.instagram.com/techy.akash_/) & Astra 6.3
* **Map Data:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [ODbL 1.0](https://www.google.com/search?q=https%3A%2F%2Fopendatacommons.org%2Flicenses%2Fodbl%2F1-0%2F) license.
  * Road network: 315 nodes, 328 segments (\~14.94 km) projected with `X = (longitude - 87.29) × 102440` and `Z = (23.09 - latitude) × 110760`.
  * Road widths estimated (secondary: 10 m, tertiary: 8.8 m, connectors: 7.6 m, station/lake approaches: 9 m / 8 m).
* **Three.js r160:** © 2010–2023 Three.js Authors — [MIT License](https://www.google.com/search?q=https%3A%2F%2Fopensource.org%2Flicenses%2FMIT).
* **Barlow / Barlow Condensed Fonts:** © 2017 The Barlow Project Authors — [SIL Open Font License 1.1](https://www.google.com/search?q=https%3A%2F%2Fscripts.sil.org%2FOFL).
