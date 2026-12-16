# 御籤 Omikuji Tracker (hackathon prototype)

Built in July 2026 for the **She Nicest - MeDo** hackathon.

At a shrine or temple in Japan, you draw an *omikuji*: a paper slip with your fortune (大吉 Great blessing … 凶 Curse) and short predictions about wishes, love, travel, lost things and more. Then the slip gets tied to a rack or forgotten in a pocket, and nobody remembers whether the predictions came true.

Omikuji Tracker keeps the slips and turns their predictions into a checklist you tick off when they come true.

## What the prototype does

- **Log:** pick a photo of the slip, enter the shrine, the fortune rank and the date, then add the predictions.
- **My slips:** a scrollable list of every slip, with a detail view.
- **Check:** every prediction from every slip in one checklist. When you tick one off, it shows how many days after the draw it came true.
- Everything is stored on the device (AsyncStorage). No account, no server.

## What's in the repo

| Path | What it is |
| --- | --- |
| `App.tsx` | The app: a single-file Expo / React Native app (generated with MeDo, then adjusted) |
| `omikuji-tracker.html` | A standalone single-file web version with a washi-paper look. Open it in a browser. |
| `assets/` | Expo icons and splash screen |

## Run it

```bash
npm install
npx expo start      # then scan the QR code with Expo Go, or press w for the web
```

Stack: Expo SDK 54, React Native 0.81, React 19, TypeScript, `expo-image-picker`, AsyncStorage.

## Status

This repository is frozen at the hackathon version. The project continues privately as an installable web app (offline-first, English and Japanese interface).
