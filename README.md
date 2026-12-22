# okano-oss

Hi, I'm Okano from Japan. I mostly build things that run in the browser, because I like not having to install anything.

## What I'm working on

**[OpenSCQ30 Web](https://github.com/shunichi19990314-oss/openscq30-web)** is the main one. It's a browser version of [OpenSCQ30](https://github.com/Oppzippy/OpenSCQ30) for configuring earbuds (EQ, ANC, tap controls, multipoint). The desktop app talks Bluetooth Classic RFCOMM, so instead of Web Bluetooth I used the Web Serial API to speak the same protocol. Works on Chrome/Edge, including ChromeOS where you can't install the desktop app.

- Demo: https://shunichi19990314-oss.github.io/openscq30-web/ (pair your earbuds first)
- If your model isn't supported yet, a compatibility report from the device screen helps a lot. There's a button that copies one without your serial number.

## Other things here

- [OpenNOW Web](https://github.com/shunichi19990314-oss/OpenNOW-web) — cloud gaming client in the browser (WebRTC)
- [NekoDroid](https://github.com/shunichi19990314-oss/NekoDroid) — Android emulator in WebAssembly, still rough
- [Web Serial Console](https://github.com/shunichi19990314-oss/web-serial-console) — serial terminal for Arduino/ESP32/Bluetooth SPP
- [Local PDF Toolkit](https://github.com/shunichi19990314-oss/local-pdf-toolkit) — merge/split/compress PDFs, everything stays on your machine
- [TabSpirit](https://github.com/shunichi19990314-oss/tabspirit) — an AI agent that lives in a browser tab, bring your own API key
- [NEO TOKYO](https://github.com/shunichi19990314-oss/cyberpunk-3d-map-walkable) — a neon city you can walk around in (Three.js)

Mostly TypeScript. Docs and UI in English and Japanese where I can manage it.

Issues and PRs are welcome. Device reports for OpenSCQ30 Web especially.
