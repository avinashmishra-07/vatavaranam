# 🌤️ Vatavaranam — Live Weather Forecast

A beautiful, responsive weather app that shows **real-time temperature, wind speed, humidity, pressure and forecasts for any place on Earth**. Built with plain HTML, CSS and JavaScript — no frameworks, no build step, and **no API key required**.

**🔗 Live demo:** `https://<your-username>.github.io/<repo-name>/`

## ✨ Features

- 🔍 Search any city worldwide with live autocomplete suggestions
- 📍 One-click "use my location"
- 🌡️ Current temperature, feels-like, humidity, pressure, sunrise & sunset
- 🌬️ Wind speed with direction and an animated compass
- ⏱️ Hourly forecast for the next 24 hours
- 📅 7-day forecast with temperature range bars
- 🔄 °C / °F (km/h / mph) toggle, remembered between visits
- 🎨 Glassmorphism UI with backgrounds that change with the weather and time of day, plus rain and snow animations
- 🕘 Recent searches saved locally
- 📱 Fully responsive

## 🛠️ Tech stack

- HTML5, CSS3 (glassmorphism, CSS animations, responsive grid)
- Vanilla JavaScript (Fetch API, async/await, localStorage, Geolocation API)
- [Open-Meteo](https://open-meteo.com/) weather and geocoding APIs (free, no key)

## 🚀 Run locally

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
# Option 1: just open index.html in your browser
# Option 2: serve it
python3 -m http.server 8000   # then visit http://localhost:8000
```

## 🌍 Deploy free with GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After about a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

## 📁 Project structure

```
.
├── index.html   # Complete app: structure, styles and logic in one file
├── LICENSE
└── README.md
```

## 🙏 Credits

Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0). Reverse geocoding for the location button by [BigDataCloud](https://www.bigdatacloud.com/).

## 📄 License

MIT — free to use, modify and share.
