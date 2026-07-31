# 🎬 SE7EN CINEMA — Movie Discovery

A movie discovery web app built with vanilla HTML, CSS, and JavaScript, powered by [The Movie Database (TMDB) API](https://www.themoviedb.org/). Browse trending movies, search for titles, and instantly see where each one is available to stream, rent, or buy legally.

**This is a discovery tool, not a streaming platform** — no video content is hosted or served. It links out to legitimate providers (Netflix, Prime Video, Apple TV, Google Play, YouTube, and more) via TMDB's watch-provider data.

## ✨ Features

- **Trending feed** — pulls the current week's trending movies from TMDB on load
- **Live search** — look up any movie by title
- **"Where to Watch"** — each title's detail view shows real streaming/rental/purchase providers for the viewer's region, sourced from TMDB/JustWatch data
- **Cinema marquee ticker** — a custom scrolling marquee animation displaying trending titles, styled after real theater signage
- **Fully responsive** — works from mobile to desktop
- **Accessible** — keyboard-navigable cards, visible focus states, respects reduced-motion preferences

## 🛠️ Tech Stack

- HTML5 / CSS3 (no framework — hand-built layout and animations)
- Vanilla JavaScript (fetch API, no build step required)
- [TMDB API v3](https://developer.themoviedb.org/docs) — trending, search, and watch-provider endpoints

## 🚀 Setup

1. Clone this repo
2. Get a free TMDB API key at [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)
3. Open `index.html` and replace the placeholder key:
   ```javascript
   const TMDB_API_KEY = "YOUR_TMDB_API_KEY_HERE";
   ```
4. Open `index.html` directly in a browser, or serve it locally:
   ```bash
   python -m http.server 8080
   ```

No backend, no database, no build tools required — it's a single static page.

## 📁 Structure

```
se7en-cinema/
├── index.html   # everything - markup, styles, and app logic
└── README.md
```

## 📈 Possible Extensions

- Filter by genre or release year
- "My Watchlist" using local storage
- TV show support (TMDB also provides TV data)
- Regional provider detection based on the visitor's location

## 📄 Credits

Movie data, posters, and watch-provider information are provided by [TMDB](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.

---

*A front-end project exploring API integration and distinctive UI design, built entirely from a mobile device using Termux.*
# movie_discovery
