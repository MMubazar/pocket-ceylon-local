<div align="center">

<img src="public/symbol.svg" alt="Pocket Ceylon logo" width="96">

# 🏝️ Pocket Ceylon

**Explore Sri Lanka in 3D, then plan your own journey.**

![Version](https://img.shields.io/badge/version-7.2.0-ffcd67)
![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-0.179-black?logo=threedotjs)
![Vite](https://img.shields.io/badge/Vite-6-646cff?logo=vite&logoColor=white)

[📸 Screenshots](#-screenshots) · [✨ Features](#-features) · [🚀 Quick start](#-quick-start) · [📚 Docs](#-documentation) · [🙏 Credits](#-credits-and-licensing)

<img src="screenshots/readme/island.jpg" alt="Pocket Ceylon home screen with an illustrated 3D island of Sri Lanka" width="100%">

</div>

Pocket Ceylon is an interactive travel atlas that runs entirely in the browser. Spin a miniature island, open 3D guides to real places and plan a drive or walk on a bundled road network. It needs no account, API key or backend.

| 📍 Sights | 🗺️ Districts | 🧭 Selectable locations | 🦚 3D Wonders | 🎧 Audio tracks | 🌐 Languages |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **2,530** | **25** | **21,598** | **60** | **21** | **EN · SI · TA** |

## 📸 Screenshots

### 🌙 The island at night

<img src="screenshots/readme/island-night.jpg" alt="The 3D island in night mode with lit towns and a lighthouse beam" width="100%">

### 🔎 Discover places

| 🏖️ Destinations | 🪨 3D place guide |
| :---: | :---: |
| <img src="screenshots/readme/destinations.jpg" alt="Destinations panel with search, filters and highlights"> | <img src="screenshots/readme/place-guide.jpg" alt="Sigiriya Lion Rock guide with a 3D miniature"> |

### 🚗 Plan a route

| ⛰️ 3D route | 🛣️ Road map |
| :---: | :---: |
| <img src="screenshots/readme/planner.jpg" alt="Matara to Colombo route on 3D terrain"> | <img src="screenshots/readme/road-map.jpg" alt="The same route on the road map"> |

**▶️ Journey preview:** watch the trip play out along the road.

<img src="screenshots/readme/journey-preview.jpg" alt="Animated car travelling from Matara to Colombo with playback controls" width="100%">

### 🐘 Ceylon Wonders

| 🌄 Sri Pada sunrise | 🐘 Sri Lankan elephant |
| :---: | :---: |
| <img src="screenshots/readme/wonders.jpg" alt="Sri Pada mountain scene with a sunrise slider"> | <img src="screenshots/readme/wonder-elephant.jpg" alt="3D elephant and calf beside water"> |

### 📱 On a phone

<p align="center">
  <img src="screenshots/readme/phone-island.jpg" alt="Home screen on a phone" width="32%">
  &nbsp;&nbsp;
  <img src="screenshots/readme/phone-planner.jpg" alt="Route planner on a phone" width="32%">
</p>

## ✨ Features

- 🏝️ **Living 3D island:** rotate and zoom through day, sunset and night, or take the narrated island tour.
- 🔎 **Smart discovery:** search 2,530 sights and filter them by district, interest and visit length.
- 🚗 **Offline routing:** compare driving and walking routes, avoid tolls and add suggested stops.
- 🎒 **15 day trips:** start from a ready-made drive and edit it to suit you.
- 🐆 **Ceylon Wonders:** explore 48 illustrated places and 12 animal species in 3D.
- 📄 **PDF travel guides:** create a printable A4 guide on your own device.
- 💾 **Private by design:** trips and bookmarks stay in your browser, and the app never asks for your location.

## 🚀 Quick start

You need [Node.js](https://nodejs.org/) 22.12 or newer.

```bash
npm ci
npm run dev
```

Open the address Vite prints in the terminal.

### 🧰 Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm test` | Runs the unit tests |
| `npm run build` | Builds the website into `dist/` |
| `npm run preview` | Serves the built website locally |
| `npm run offline` | Packs the whole app into one offline HTML file |
| `npm start` | Serves that offline file at `http://127.0.0.1:4178` |

> 💡 The offline HTML file is large and is not tracked by Git. Run `npm run offline` before `npm start` on a fresh clone.

## 🛠️ Tech stack

| Part | Built with |
| --- | --- |
| 🎨 Interface | React 19, plain CSS, Lucide icons |
| 🧊 3D scenes | Three.js and a custom WebGL2 island renderer |
| 🧭 Routing | OpenStreetMap road graph in a Web Worker |
| 🗺️ Maps | Vector map drawn from bundled data, with no tile server |
| ⚡ Build | Vite 6 |

## 📁 Project structure

```text
├── src/
│   ├── atlas/      # Destinations, planner, routing, trips and PDF guides
│   ├── wonders/    # 3D places and wildlife
│   └── world/      # The home-screen island
├── public/         # Map data, audio, fonts and artwork
├── scripts/        # Build, packaging and report scripts
├── tools/          # Python tools that rebuild the map data
├── tests/          # Unit and browser tests
├── examples/       # Sample trips and PDF guides
└── reports/        # Data sources, coverage and photo credits
```

## 📚 Documentation

- 📖 [User guide](USER-GUIDE.md): full instructions, map controls and data rebuilds
- 🦚 [Wonders guide](WONDERS.md)
- 📊 [Data coverage](COVERAGE.md)
- 🧪 [Test report](TEST-REPORT.md)
- 🇱🇰 [Sinhala instructions](START-HERE-SI.txt)

## ⚠️ Before you travel

Routes and times are offline estimates without live traffic, weather or closures. The 3D models are artistic illustrations. Check opening hours, access and road conditions locally.

## 🙏 Credits and licensing

- 💛 This is a copy of the original [Pocket Ceylon](https://github.com/theshangeeth123/POCKET-CEYLON) by [theshangeeth123](https://github.com/theshangeeth123), with small layout and asset-path changes.
- 🗺️ Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the ODbL. Terrain data comes from Mapzen and its sources.
- 📷 Each photograph keeps its own licence. See the [photo credits](reports/PHOTOS.md) and [full credits](CREDITS.md).
- 📌 No licence file is included for the application code. Ask the original author before reusing or publishing it.
