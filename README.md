# 🛰 GEOINT — Geopolitical Intelligence Monitor

> A Chrome Extension for real-time military movements, flight tracking, vessel monitoring, OSINT news, and geopolitical market signals — all in one panel while you browse X/Twitter.

![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-4285F4?logo=googlechrome&logoColor=white)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-green)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite)

---

## 📸 Features

| Tab | Description |
|-----|-------------|
| 🗺 **Map** | Dark-mode Leaflet map with conflict events, military flights, and naval vessels |
| ✈ **Air** | Real-time ADS-B flight data — highlights military callsigns |
| ⚓ **Sea** | Naval and merchant vessel tracking via AIS |
| 📰 **OSINT** | Aggregated news with sentiment analysis and region filtering |
| 📈 **Markets** | Defense stocks, energy, commodities, and FX pairs with a geopolitical risk index |
| 🔔 **Alerts** | Watchlist triggers for keywords, regions, or assets |

---

## 🚀 Quick Start

### Prerequisites
- [Node.js](https://nodejs.org) 18+
- npm (comes with Node)

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/geoint-extension.git
cd geoint-extension
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure API keys
```bash
cp .env.example .env
```
Open `.env` and add your API keys (see [API Keys](#-api-keys) below).

### 4. Build
```bash
npm run build
```

### 5. Load in Chrome
1. Go to `chrome://extensions`
2. Enable **Developer mode** (top right)
3. Click **Load unpacked** → select the `dist/` folder

---

## 🔑 API Keys

The extension uses mock data by default. Add real keys to `.env` to enable live feeds.

| Service | Data | Cost | Link |
|---------|------|------|------|
| **OpenSky Network** | Flights | Free (no key needed) | [opensky-network.org](https://opensky-network.org) |
| **MarineTraffic** | Vessels | Paid | [marinetraffic.com](https://www.marinetraffic.com/en/online-services/plans) |
| **NewsAPI** | OSINT news | Free (100 req/day) | [newsapi.org](https://newsapi.org) |
| **Alpha Vantage** | Markets | Free tier | [alphavantage.co](https://www.alphavantage.co/support/#api-key) |
| **ACLED** | Conflict events | Free (register) | [acleddata.com](https://acleddata.com/register) |
| **Mapbox** | Premium map tiles | Free tier | [mapbox.com](https://account.mapbox.com) |

---

## 🗂 Project Structure

```
geoint-extension/
├── manifest.json               # Chrome Extension Manifest V3
├── popup.html                  # Extension popup entry point
├── vite.config.ts              # Vite + CRXJS build config
├── .env.example                # Environment variable template
├── src/
│   ├── App.tsx                 # Root component & tab state
│   ├── main.tsx                # React entry point
│   ├── types/index.ts          # All TypeScript types
│   ├── components/
│   │   ├── MapTab.tsx          # Leaflet map with layers
│   │   ├── FlightsTab.tsx      # ADS-B flight list
│   │   ├── VesselsTab.tsx      # AIS vessel list
│   │   ├── NewsTab.tsx         # OSINT news feed
│   │   ├── MarketsTab.tsx      # Market data + risk index
│   │   └── AlertsTab.tsx       # Watchlist & triggers
│   ├── utils/
│   │   ├── api.ts              # API service layer
│   │   └── mockData.ts         # Development mock data
│   ├── background/index.ts     # Service worker
│   └── content/index.tsx       # X/Twitter injection script
```

---

## 🛠 Development

```bash
npm run dev      # Dev server with hot reload
npm run build    # Production build → dist/
```

After code changes in dev mode, refresh the extension at `chrome://extensions`.

---

## 📅 Roadmap

- [ ] Full ACLED live conflict event integration
- [ ] Geofence alert drawing tool on map
- [ ] Satellite imagery overlay (Sentinel Hub)
- [ ] AI-powered risk summary (Claude API)
- [ ] X/Twitter OSINT feed integration
- [ ] True sidebar embed mode in X layout
- [ ] Firefox support

---

## ⚠️ Legal & Ethics

All data sources are public and open. This tool is for OSINT research and awareness only. Do not use for operational military targeting or surveillance. Review each API provider's Terms of Service before commercial deployment.

---

## 📄 License

MIT
