# 🎬 CineVerse

A modern movie and entertainment discovery website built with plain HTML, CSS and JavaScript. No build step and no dependencies. It uses real posters and trailers from [TMDB](https://www.themoviedb.org/) and YouTube.

## ✨ Features

**Visuals**
- 3D tilted poster wall in the background that scrolls on its own
- Auto-scrolling movie rows that pause on hover, plus a Top 10 row with big numbers
- Hero banner with 3D parallax and a trailer that autoplays behind the title
- Poster cards that tilt in 3D and play a muted trailer when you hover over them
- **Ambient glow:** the whole page lights up in the colour of the movie you hover over

**Smart features**
- 🎭 **Mood Match:** pick a mood (Chill, Hyped, Mind-bending, Scared, Romantic, Escape) and get matching movies
- 🎲 **Surprise Me:** a slot-machine style random movie picker
- ⚔️ **Movie Battle:** choose between two movies; winners go to My List
- ✨ **Picked for you:** recommendations that learn from your List, views and battles
- 🕘 **Recently Viewed** row
- 🎤 **Voice search** (Chrome and Edge)
- 🎨 **Accent colour picker**
- My List, recently viewed and accent colour are saved in your browser
- Search, genre filters, full trailer player, responsive layout, light and dark support

## 🚀 Quick start

1. **Get a free TMDB API key:** create an account at themoviedb.org, then go to *Settings → API → Create → Developer*. Copy the short **API Key (v3 auth)**.
2. **Clone the project**
   ```bash
   git clone https://github.com/YOUR-USERNAME/cineverse.git
   cd cineverse
   ```
3. **Add your key**
   ```bash
   cp config.example.js config.js
   ```
   Open `config.js` and replace `YOUR_TMDB_API_KEY` with your key. `config.js` is listed in `.gitignore`, so it is never committed.
4. **Run it through a local server** (trailers will not play from a double-clicked file):
   ```bash
   python -m http.server 8000
   ```
   Then open <http://localhost:8000>. You can also use the VS Code *Live Server* extension or `npx serve`.

Without a key the site still works in demo mode, using generated posters.

## 📁 Project structure

```
cineverse/
├── index.html          # the whole app (HTML, CSS, JS)
├── config.example.js   # template for your API key
├── config.js           # your key (ignored by git)
├── .gitignore
└── README.md
```

## 🌐 Publish on GitHub

```bash
git init
git add .
git commit -m "Initial commit: CineVerse"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/cineverse.git
git push -u origin main
```

**Host it free with GitHub Pages:** go to *Settings → Pages*, choose the `main` branch and `/ (root)`. Because `config.js` is not pushed, open your live site once as `https://YOUR-USERNAME.github.io/cineverse/?key=YOUR_KEY`. The key is then saved in your own browser.

> ⚠️ **About API keys:** a key used in browser code can be seen by anyone who visits the site. A TMDB key is free and low risk, but for a public product put the TMDB requests behind a small server or serverless function (for example Cloudflare Workers) and keep the key there. Never commit your key to a public repository.

## 🛠️ Tech

HTML5, CSS3 (3D transforms, animations), vanilla JavaScript, Canvas, Web Speech API, TMDB API, YouTube embeds.

## 📜 Credits and disclaimer

This product uses the TMDB API but is not endorsed or certified by TMDB. Movie data and images are provided by TMDB. Trailers play through YouTube. CineVerse is a learning project and does not stream full movies. Add your own `LICENSE` file before sharing the code.
