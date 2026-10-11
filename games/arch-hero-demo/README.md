# Arch Hero Demo

A small, original endless-runner demo. Tap, click or press Space to jump over
grey blocks, collect gold coins, and beat your best score.

All characters and art are original and drawn in code.

## Play

Open `index.html` in any modern browser. No build step or server is needed.

- **Desktop:** Space, Up arrow, or W to jump; mouse click also works.
- **Phone:** tap anywhere.

The best score is saved in `localStorage` on the device.

## Files

- `index.html`: the whole game (canvas rendering, physics, input, and scoring).
- `README.md`: this file.

## Android

This demo runs in a browser. To ship it as an Android app, wrap it with a
WebView shell such as [Capacitor](https://capacitorjs.com/) (`npx cap add android`)
or port the logic to a native engine later. The game code is self-contained
and does not depend on any external assets.
