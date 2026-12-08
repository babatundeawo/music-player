# Pulse

A fast, installable music player for the browser. Play, pause, skip, shuffle and repeat.

[Live site](https://babatundeawo.github.io/music-player/) · [Customizing](docs/CUSTOMIZING.md) · [Deployment](docs/DEPLOYMENT.md)

## About

Pulse is a single-page player with a spinning-disc cover, per-song colour themes, light and dark modes, media-key and lock-screen controls, and an installable app experience on Android and iOS.

## Features

- Play, pause, previous, next, seek, volume, shuffle, repeat all and repeat one
- Keyboard shortcuts: Space, left and right arrows (5 seconds), N, P, M
- Lock-screen and headset controls through the Media Session API
- Light and dark themes that follow your device and remember your choice
- Installable as an app, with an update prompt when a new version is live
- No trackers, no third-party requests

## Tech stack

Hand-written HTML, CSS and JavaScript. No framework, no build step. Deployed with GitHub Actions to GitHub Pages.

## Project structure

```
index.html            The player (page, styles and script)
tracks.json           The playlist
music/                Audio files
icons/                App icons
sw.js                 Service worker (offline app shell, update flow)
manifest.webmanifest  Install details
docs/                 Guides for the site owner
.github/              Deployment workflow and Dependabot
```

## Credits

The four demo songs are original instrumental tracks generated for this project. Icons and artwork are drawn in SVG and code.

## License

No license has been chosen yet. Add a `LICENSE` file to choose one.
