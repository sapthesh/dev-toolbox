<div align="center">
   
# Dev Toolbox

![Dev Toolbox](https://techity.eu.org/imgs/2026/12/89b5ebdace530559.png)

**111 developer tools in a single page. Runs entirely in the browser.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Tools](https://img.shields.io/badge/tools-111-222222?style=flat-square)](#tools)
[![Offline](https://img.shields.io/badge/offline-yes-222222?style=flat-square)](#privacy)
[![Tracking](https://img.shields.io/badge/tracking-none-222222?style=flat-square)](#privacy)
[![Build](https://img.shields.io/badge/build-none_required-222222?style=flat-square)](#quick-start)
<a href="https://hits.sh/github.com/sapthesh/dev-toolbox/"><img alt="Hits" src="https://hits.sh/github.com/sapthesh/dev-toolbox.svg?view=today-total&color=fe7d37"/></a>

[![HTML5](https://img.shields.io/badge/HTML5-222222?style=flat-square&logo=html5&logoColor=white)](#tech-stack)
[![CSS3](https://img.shields.io/badge/CSS3-222222?style=flat-square&logo=css3&logoColor=white)](#tech-stack)
[![JavaScript](https://img.shields.io/badge/JavaScript-222222?style=flat-square&logo=javascript&logoColor=white)](#tech-stack)


Author: **sapthesh**

</div>

---

## Contents

- [Overview](#overview)
- [Privacy](#privacy)
- [Quick start](#quick-start)
- [Tools](#tools)
- [GitHub Pages](#github-pages)
- [Project structure](#project-structure)
- [Tech stack](#tech-stack)
- [AI-agent modes](#ai-agent-modes)
- [Known limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Dev Toolbox is a single-page collection of 111 IT and developer tools,
organised in a grouped, searchable sidebar with the selected tool in the
main content area.

- No server, no build step, no account
- Works from `file://`, GitHub Pages, or any static host
- Dark / light mode toggle in the top bar
- Live search across all tools — `Cmd/Ctrl + K` focuses the search box
- Usage guides and agent documentation live in a separate Docs & Usage view
- Mobile layout: sidebar stacks full-width above the content
- Footer: Dev Toolbox by sapthesh · MIT License · Fully offline · No telemetry

Open `index.html` in a modern browser. That is the full installation.

---

## Privacy

No telemetry. No tracking. No network calls.

Verified by audit of the shipped HTML on 2026-11-30:

| Check | Result |
|---|---|
| External script / style loads (`src` / `href` to `https://`) | 0 |
| CDN, Google Fonts, `@import` | None — libraries and fonts are local |
| Analytics (GA, Plausible, Mixpanel, Segment, Hotjar, Pixel) | None |
| `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `sendBeacon` | None in tool code |
| Cookies, `localStorage`, `sessionStorage`, IndexedDB | None |
| Remaining `https://` strings | SVG namespace, `example.com` samples, library license comments only |

Passwords, keys, hashes and files you enter never leave your device.
Randomness and cryptography use the browser Web Crypto API locally
(`crypto.getRandomValues`, `crypto.subtle`).

> Note on badges: the shields at the top of this README are images served
> by shields.io when GitHub renders the README. They are not part of
> `index.html` and do not affect the toolbox itself, which loads nothing
> external.

---

## Quick start

**Open the file**

1. Download `index.html` (single-file version).
2. Open it in Chrome, Edge, Firefox or Safari.

**Or serve locally**

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

```bash
npx serve .
```

---

## Tools

### Crypto & Security

| Tool | Notes |
|---|---|
| UUID Generator | v4, batches, uppercase / no-hyphens |
| Token Generator | 5 character sets, length 8–128, prefix, batches |
| Hash Text | MD5, SHA-1, SHA-256, SHA-384, SHA-512 + checker to fix / verify a hash |
| Bcrypt | Hash & verify, cost 4–14 |
| HMAC Generator | — |
| Encryption / Decryption | AES-256-GCM |
| BIP39 Passphrase Generator | — |
| RSA Key Pair Generator | 2048 / 3072 / 4096, PEM export |
| Password Strength Analyser | Entropy and strength meter |
| Basic Auth Generator | — |
| OTP Code Generator | TOTP / HOTP |
| Password Generator | Length, character sets, exclude look-alikes |
| JWT Generator / Signer | HS256/384/512 signing |
| File Hash / Checksum | SHA-256/512 + MD5 of a file |
| PKCE Generator | code_verifier + S256 challenge |
| ECDSA Key Pair Generator | P-256 / P-384 PEM |

### Generators

| Tool | Notes |
|---|---|
| ULID Generator | Timestamp breakdown + decoder |
| Random Port Generator | — |
| Lorem Ipsum Generator | — |
| UUID v7 + NanoID Generator | Time-ordered UUID + short IDs |

### Converters

| Tool | Notes |
|---|---|
| Slugify String | — |
| Date-Time Converter | Timestamp / date both ways |
| Integer Base Converter | BigInt-exact |
| Roman Numeral Converter | 1–3999, both ways, strict validation |
| Base64 String Converter | — |
| Base64 File Converter | — |
| Color Converter | HEX / RGB / HSL / HSV / CMYK |
| Case Converter | 13 styles |
| Text to NATO Alphabet | — |
| Text to Binary | — |
| Text to Unicode | Decimal / hex / binary / U+ / HTML entity |
| YAML to JSON | — |
| JSON to YAML | — |
| TOML to JSON | — |
| JSON to TOML | — |
| YAML to TOML | — |
| TOML to YAML | — |
| JSON to XML | — |
| XML to JSON | — |
| JSON to CSV | — |
| CSV to JSON | — |
| Markdown to HTML | — |
| URL Encoder / Decoder | — |
| HTML Entities | — |
| Temperature Converter | — |
| Time Zone Converter | Intl API, multiple zones |
| Contrast Checker WCAG | Ratio + AA/AAA |
| Hex / Base32 / Base58 Converter | Encode / decode |
| Data Size Converter | Decimal vs binary |

### Web & Dev

| Tool | Notes |
|---|---|
| URL Parser | — |
| Device Information | — |
| Meta Tag Generator | — |
| JWT Parser | — |
| Keycode Info | — |
| HTML Compiler | Live HTML / CSS / JS preview |
| HTML WYSIWYG Editor | — |
| User-Agent Parser | — |
| HTTP Status Codes | — |
| JSON Diff | — |
| Safelink Decoder | — |
| Git Memo | — |
| JSON Viewer | — |
| JSON Formatter & Minify | Minify is a button inside this tool |
| SQL Prettify | — |
| Chmod Calculator | — |
| Docker Run → Compose | — |
| XML Formatter | — |
| YAML Viewer | — |
| Regex Tester | — |
| Regex Memo | — |
| MIME Types | — |
| Crontab Generator | With next-run times |
| JSONPath Tester | Query JSON by path |
| CSS Formatter & Minifier | Pretty + minify |
| cURL → Fetch / Python Converter | Paste curl, get code |
| SemVer Comparator / Bumper | Compare, bump, range check |
| .env Generator / Parser | JSON/YAML ↔ dotenv |
| Robots.txt / Sitemap Generator | Form-based |

### Text Tools

| Tool | Notes |
|---|---|
| Email Normalizer | — |
| Text Statistics | — |
| Emoji Picker | — |
| String Obfuscator | — |
| Text Diff | — |
| Numeronym Generator | — |
| ASCII Art Text Generator | — |
| Text to ASCII / Unicode | Table view |
| Markdown Table Generator | CSV/TSV to aligned table |
| Morse Code Converter | Text ↔ Morse + audio |

### Network

| Tool | Notes |
|---|---|
| IPv4 Subnet Calculator | — |
| IPv4 Address Converter | — |
| IPv4 Range Expander | — |
| MAC Address Lookup | Built-in common-vendor list |
| MAC Address Generator | — |
| IPv6 ULA Generator | — |
| IPv6 Subnet Calculator | Network, range, count |

### Date, Math & Calc

| Tool | Notes |
|---|---|
| PDF Signature Checker | Signature structures only, see limitations |
| Chronometer | — |
| Math Evaluator | — |
| ETA Calculator | — |
| Percentage Calculator | — |
| Benchmark Builder | — |
| Phone Parser & Formatter | — |
| IBAN Validator & Parser | — |
| Date Difference / Age Calculator | Days + age breakdown |
| Luhn Validator | Check + check digit |

### Media & More

| Tool | Notes |
|---|---|
| QR Code Generator | — |
| WiFi QR Code Generator | — |
| SVG Placeholder Generator | — |
| Camera Recorder | Needs camera permission |
| Image Resizer / Converter | Canvas PNG/JPG/WebP |
| QR Code Decoder | Upload/camera, vendored jsQR |

---

## GitHub Pages

**Single-file version** — easiest, works with web upload:

1. Create a repository, e.g. `dev-toolbox`.
2. Upload `index.html`, `README.md` and `LICENSE` to the repo root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**,
   choose `main` and `/ (root)`, then **Save**.
5. The live URL appears at the top of the Pages settings after the first
   deploy (1–2 minutes): `https://<username>.github.io/<repo>/`

**Multi-file version** — cleaner Git history, use `dev-toolbox-source.zip`:

```bash
git init
git add index.html assets README.md LICENSE
git commit -m "Dev Toolbox — 111 tools, fully offline"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

Then enable Pages as above.

| Version | Size | Upload method |
|---|---|---|
| Single-file `index.html` | ~1.4 MB | Web UI or `git push` |
| Multi-file (`index.html` + `assets/`) | ~284 KB zipped, ~488 KB unzipped | Local `git push` (binary fonts included) |

Custom domain: **Settings → Pages → Custom domain**, then follow GitHub's
DNS instructions and enable **Enforce HTTPS**.

---

## Project structure

**Single-file export**

```text
index.html    Everything inlined: HTML + CSS + JS + fonts as data URIs
README.md
LICENSE
```

**Multi-file source**

```text
index.html
assets/
  js-yaml.min.js     YAML parser, vendored
  bcrypt.min.js      bcryptjs, vendored
  qrcode.min.js      qrcode-generator, vendored
  jsqr.js            jsQR 1.4.0, vendored
  fonts.css          @font-face rules
  *.woff2            JetBrains Mono, Manrope, Outfit (14 files)
README.md
LICENSE
```

No `package.json`, no bundler, nothing to install. `build_export.py`
(in the export folder) rebuilds the single-file version from the
multi-file source by inlining the libraries and fonts.

---

## Tech stack

| Layer | Choice |
|---|---|
| Markup / style / logic | HTML, CSS, vanilla JavaScript — no framework |
| Crypto / randomness | Web Crypto API (`crypto.subtle`, `getRandomValues`) |
| YAML | js-yaml, vendored locally |
| Bcrypt | bcryptjs, vendored locally |
| QR codes | qrcode-generator + jsQR 1.4.0, vendored locally |
| Fonts | JetBrains Mono, Manrope, Outfit — self-hosted woff2 |

Browser support: modern evergreen browsers with Web Crypto (Chrome, Edge,
Firefox, Safari). Camera Recorder needs camera permission; file tools
need the File API. Tools show an in-page message when an API is missing.

---

## AI-agent modes

The UUID tool can be driven without clicking:

| Mode | Usage |
|---|---|
| Raw text | `?raw=1` — UUIDs only, one per line |
| JSON | `?format=json` |
| Count | `?count=1` to `?count=100` |
| Uppercase | `?uppercase=1` |
| No hyphens | `?hyphens=0` |
| JS API | `window.UUIDGenerator.generate()` / `.batch(n, options)` / `.current()` |
| DOM hooks | `#uuidDisplay[data-uuid]`, `#uuidJsonData`, `#agentOutput` |
| postMessage | Send `uuid:generate`, receive `uuid:result` |

Example: `index.html?raw=1&count=5&uppercase=1`

This is a static page, so there is no server endpoint to `curl` without a
browser. These modes work in regular and headless/agent browsers. Full
parameter tables are in the in-page Docs & Usage view.

---

## Known limitations

- **MAC Address Lookup** — built-in common-vendor list, not a live OUI
  database. Uncommon vendors may show as unknown.
- **PDF Signature Checker** — reports signature structures present in the
  file. It does not validate certificate chains or revocation.
- **Camera Recorder** — requires camera permission and a secure context
  (`https://`, `localhost`, or `file://` depending on browser).

---

## Contributing

Pull requests are welcome. Keep the core rules:

1. Stay offline — no CDN links, no external fonts, no analytics. Vendor
   new libraries under `assets/` with a pinned version.
2. No telemetry — no tracking, beacons or network calls.
3. Keep the layout — grouped sidebar, dark/light mode, Docs & Usage as
   its own view.
4. Test in the live page — click the actual tool in a browser and check
   the output before submitting.

---

## License

[MIT](LICENSE) — Copyright (c) 2026 sapthesh

---

<div align="center">

111 tools · fully offline · no telemetry · no tracking

</div>
