# Yokeko Docking

Hyper-local wind and current conditions for docking at Yokeko Point on Fidalgo Island.

Wind data comes from Weather Underground PWS **KWAANACO307** (Elliott_Dewey), roughly 670 m NNE across Similk Bay with matched shoreline aspect. Tidal current at Yokeko Point is (for now) modeled; NOAA harmonic prediction integration is the next step.

## Files

```
yokeko-dock/
  index.html            main app
  manifest.json         PWA manifest
  icon.svg              source icon
  icon-192.png          Android/PWA
  icon-512.png          Android/PWA splash
  apple-touch-icon.png  iOS home screen (180x180)
  favicon-32.png        browser tab
```

## API key

The Weather Underground API key is **not** stored in the repo. On first launch the footer shows "No API key · add key" — tap it and paste your 32-character key. The key is saved to browser localStorage and persists across sessions and reinstalls of the home-screen icon.

If the app can't reach WU (rate limit, expired key, network issue), the footer shows "Live wind unavailable · update" — same flow.

## Deploy to GitHub Pages

Add this folder to a repo that has Pages enabled. For example, if your Pages site lives at `yokekokevin.github.io`, drop the folder in the repo root and the app will be at:

```
https://yokekokevin.github.io/yokeko-dock/
```

Same pattern as your existing yokeko-current app.

## Install on phone

Open the URL in Safari (iOS) or Chrome (Android), tap the share/menu button, choose "Add to Home Screen". The icon appears on your home screen; the app opens fullscreen without browser chrome. Tap the footer's "add key" link once and you're done.
