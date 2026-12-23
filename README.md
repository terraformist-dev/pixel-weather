# Pixel weather

A pixel art weather app. A dithered view across the Thames changes with the hour and the weather. Drag along the 24 bars to move through the day.

Everything is in `index.html`. There is nothing to install or build.

## Put it online

1. Make the repository public: Settings > General > Danger Zone > Change visibility.
2. Go to Settings > Pages. Under Branch, choose `main` and `/ (root)`, then Save.

## Install it as an app

Open the website in Chrome on Android, tap the three-dot menu, then Add to Home screen > Install.

## Change the place

Edit the `PLACE` line near the top of the script in `index.html`:

```js
const PLACE={name:'London',lat:51.5074,lon:-0.1278};
```

The skyline is drawn as London whichever place you choose.

## Weather data

Live forecasts come from [Open-Meteo](https://open-meteo.com/), which is free for non-commercial use and needs no API key. If the forecast can't load, the app shows a made-up sample day.
