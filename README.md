# Quran Listening — Malayalam

A responsive static web app for listening through 114 Malayalam Quran Surah recordings. Each MP3 contains a full Surah, so completion and remaining time are tracked per Surah rather than per verse.

The player includes seeking, playback speed, previous and next controls, auto-play, repeat, shuffle, favorites, and resume support. Completion and the last playback position are saved in the browser's local storage. The library shows each recording's duration and the dashboard estimates how much listening time remains. The responsive dashboard uses the included mosque artwork and plays its ambient mosque video only while Quran audio is playing. A rotating Quran verse feature shows short English excerpts from Dr. Mustafa Khattab's The Clear Quran translation with chapter and verse references linked to Quran.com. Navigation includes progress, downloads, and listening settings.

## Run locally

Keep `index.html`, `styles.css`, `app.js`, `tracks.js`, `player-artwork.png`, `player-ambient.mp4`, and the `Malayalam only` folder together. From this directory, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish on GitHub Pages

The included `.github/workflows/pages.yml` deploys the site when changes are pushed to `main`. In the GitHub repository, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The site includes the audio recordings, so anyone who can access the site can listen to and download them.
