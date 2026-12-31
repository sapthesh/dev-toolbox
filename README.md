<div align="center">

# Dev Toolbox
![Dev Toolbox](https://techity.eu.org/imgs/2026/12/89b5ebdace530559.png)

**311 developer tools in a single page. Runs entirely in the browser.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Tools](https://img.shields.io/badge/tools-311-222222?style=flat-square)](#tools)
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

Dev Toolbox is a single-page collection of 311 IT and developer tools,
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
| AES Key Generator | AES-GCM / AES-KW / HMAC, hex / Base64 / JWK |
| Ed25519 Key Pair Generator | Web Crypto, PEM export |
| ECDH Shared Secret | P-256, both sides derive the same secret |
| HKDF Derive Key | RFC 5869, salt / info / length |
| PBKDF2 Key Derivation | Salt, iterations, hash, length |
| Diceware Passphrase | Random words, 4–8 words |
| Digital Signature Sign / Verify | ECDSA P-256, SHA-256 |
| SSH Key Generator | Ed25519, OpenSSH public-key line |
| PEM / DER Converter | Both directions |
| Key Fingerprint | SHA-256 hex + OpenSSH-style Base64 |
| Hash Identifier | Guess by length / charset |
| Salt Generator | Hex / Base64 / URL-safe |
| Secure Random Bytes | crypto.getRandomValues |
| X.509 Certificate Viewer | Subject / issuer / validity, best-effort parser |

### Generators

| Tool | Notes |
|---|---|
| ULID Generator | Timestamp breakdown + decoder |
| Random Port Generator | — |
| Lorem Ipsum Generator | — |
| UUID v7 + NanoID Generator | Time-ordered UUID + short IDs |
| Fake Person Generator | Test records only, US / UK / India |
| Fake Address Generator | Test addresses only |
| Credit Card Test Number Generator | Luhn-valid test numbers only, not real cards |
| IBAN Generator | Test IBANs with valid check digits |
| Random Date Generator | ISO / US / UK / Unix |
| Random Color Palette Generator | 5 colours, click a swatch to copy |
| Random Name Generator | Any / male / female |
| Random Word Generator | Built-in ~280-word list |
| Random Sentence Generator | Built-in word banks |
| Coupon Code Generator | Prefix, groups, character set |
| Serial Number Generator | Segments, separator, character set |
| Barcode Number Generator (EAN-13) | Valid check digit |
| Checklist Generator | Lines to numbered Markdown checklist |
| Random Picker | Pick N random items from a list |
| Team Picker / Group Splitter | Shuffled split into N teams |
| Secret Santa Matcher | Derangement, nobody draws themselves |
| Coin Flipper | N flips, heads/tails tally |
| Rock Paper Scissors | Local random opponent, session score |
| Invoice Number Generator | Prefix + year + sequence, batch |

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
| Contrast Checker (WCAG) | Ratio + AA/AAA |
| Hex / Base32 / Base58 Converter | Encode / decode |
| Data Size Converter | Decimal vs binary |
| Binary / Hex / Octal Converter | All bases at once, BigInt-exact |
| Decimal to Fraction | Simplest fraction + mixed number |
| Unicode Normalizer | NFC / NFD / NFKC / NFKD + code points |
| HTML to Markdown | Basic converter for clean markup |
| Number to Words | Up to trillions, with decimals |
| Words to Number | English words back to digits |
| Speed Converter | km/h / mph / m/s / knots / ft/s |
| Pressure Converter | Pa / bar / psi / atm / mmHg |
| Volume Converter | L / mL / m³ / gallons / cups |
| Area Converter | m² / ft² / acres / hectares |
| Length Converter | m / km / miles / yards / feet / inches |
| Weight Converter | kg / g / lb / oz / tonnes / stone |
| Power Converter | W / kW / MW / hp / BTU/h |
| Cooking Converter | Cups / spoons / ml / grams, per-ingredient density |
| Base64 URL-safe Converter | Standard ↔ URL-safe, encode / decode |
| Quoted-Printable Encoder / Decoder | MIME QP, soft breaks at 76 chars |
| JSON to Properties (.properties) | Nested keys become dot-separated |
| Properties to JSON | key=value / key: value lines |
| JSON to INI | Nested objects become [sections] |
| INI to JSON | Sections and key = value |
| XML to Properties | Dot-path leaf values, basic structure |
| CSV to XML | Header row becomes element names |
| TSV to JSON | Header row + rows to JSON array |
| JSON to TSV | Array of objects to tab-separated |
| Markdown to Plain Text | Strips headings, links, lists, code |
| Plain Text to Markdown | Heuristic headings and bullets |
| RTF to Plain Text | Simple control-word strip |
| BBCode to HTML | b, i, url, img, code, quote, list |
| HTML to BBCode | Basic tags back to BBCode |
| Wiki Markup to HTML | Basic [[links]], bold, headings |
| LaTeX to Plain Text | Simple command strip |
| Degrees / Minutes / Seconds Converter | Decimal ↔ DMS |
| GPS Coordinates Converter | Decimal ↔ DMS with N/S/E/W |
| Time to Decimal Hours | 1:30 → 1.5 |
| Decimal Hours to Time | 1.5 → 1:30:00 |
| Gray Code Converter | Binary ↔ Gray code |
| Endianness Converter | Hex byte swap, 16/32/64-bit |
| Bitwise Calculator | AND/OR/XOR/NOT/shifts, hex/dec/bin |
| Float to Hex (IEEE 754) | 32/64-bit |
| Hex to Float (IEEE 754) | 32/64-bit |
| Excel Column Letter to Number | A=1, AA=27, both directions |
| Shoe Size Converter | US/UK/EU, men/women, approximate |
| Fuel Economy Converter | MPG (US) ↔ L/100km |
| Data Rate Converter | bps/Kbps/Mbps/Gbps, bits vs bytes |
| Angle Converter | Degrees/radians/gradians/turns |
| Energy Converter | J/kJ/cal/kcal/kWh/BTU |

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
| HTTP Headers Parser | Flags duplicates, explains common headers |
| Cookie Parser / Generator | Parse Cookie header / build Set-Cookie |
| OpenAPI / Swagger Validator | Structural check (JSON or YAML) |
| HTML Minifier | With bytes saved |
| JS Beautifier | Simple formatter, not a full parser |
| JSON Schema Validator | Types, required, ranges, patterns |
| XML to YAML | Via JSON, @attributes kept |
| YAML to XML | Configurable root element |
| .gitignore Generator | Per-stack templates |
| Dockerfile Generator | Base image, port, start command |
| Nginx Config Generator | Static site or reverse proxy |
| Apache .htaccess Generator | HTTPS, www, caching, compression |
| SVG Optimizer | Strips comments / whitespace |
| CSS Variables Extractor | --vars with usage counts |
| HTML Table to JSON | First row as headers |
| JSON to HTML Table | Array of objects to markup |
| Query String Builder / Parser | Decoded key/value pairs |
| Cache-Control Header Builder | public / private / max-age / immutable |
| CORS Header Builder | Origins, methods, headers, credentials |
| Content-Security-Policy Builder | Per-source directives |
| vCard Generator | Fields to .vcf text |
| iCalendar (.ics) Event Generator | Fields to .ics text |
| vCard Parser | .vcf text to readable fields |
| .ics Parser | .ics text to readable event fields |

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
| Text Reverser | Whole text / per word / line order |
| ROT13 / Caesar Cipher | Shift 1–25, encode / decode |
| Atbash Cipher | A↔Z, encode = decode |
| Vigenère Cipher | Keyword, letters only |
| Acronym Generator | Skips small words optionally |
| Palindrome Checker | Ignores case / spaces / punctuation |
| Readability Score | Flesch Reading Ease + grade level |
| Text Summarizer | Simple extractive, keyword-scored |
| Character Frequency Counter | Counts, percentages, bars |
| Duplicate Lines Remover | Keeps first occurrence |
| Sort Lines | A–Z / Z–A / numeric / length |
| Shuffle Lines | Cryptographic randomness |
| Trim Whitespace Lines | Trim, drop empties, collapse spaces |
| Markdown Checklist Formatter | Lines to - [ ] checklist |
| Meeting Notes Template Generator | Date, attendees, agenda, actions |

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
| IPv6 Expander / Compressor | All 8 groups ↔ shortest form |
| IPv6 to IPv4 | Mapped, 6to4, Teredo |
| IP Address Classifier | Private / public / loopback / multicast |
| TCP / UDP Port Reference | Built-in common-ports table |
| CIDR Calculator | Supernet + subnet splits |
| Network Speed Calculator | Download time from size and speed |
| Subnet Mask Converter | CIDR ↔ dotted ↔ wildcard |
| IPv4 Binary Converter | Dotted ↔ 32-bit binary |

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
| Countdown Timer | Live ticking to a date/time |
| Business Days Calculator | Mon–Fri count or add (no holidays) |
| Week Number Calculator | ISO week, week year, day of year |
| Time Duration Calculator | Sum or convert (1h 30m, 90:00) |
| Loan / Mortgage Calculator | Payment, interest, extra payments |
| Compound Interest Calculator | With contributions, year-by-year |
| Tip Calculator | Tip, total, per-person share |
| BMI Calculator | WHO category |
| Random Number Generator | Range, unique, sorted |
| Prime Number Checker / Generator | Check, list, nth prime |
| Decision Matrix Calculator | Weighted criteria scoring, JSON input |
| Pomodoro Timer | 25/5/15 min, start/pause/reset, in-tab only |
| Dice Roller | NdM + modifier, session history |
| Timesheet Calculator | Clock-in/out lines to total hours |
| Overtime Calculator | Regular + overtime pay |
| Salary Calculator | Gross/net with user-entered tax %, estimate |
| Unit Price Calculator | Price per unit, compare two items |
| Discount Calculator | Final price + amount saved |
| VAT / GST Calculator | Add/remove tax at user-entered rate |
| Split Bill Calculator | Total + people + tip to per-person |
| Savings Goal Calculator | Months to reach a goal |
| Pace Calculator | Distance + time to pace per km/mile |
| Sleep Cycle Calculator | 90-min cycles, general guidance only |
| GPA Calculator | Grades + credits, 4.0/5.0 scale |
| Factorial / Combinations / Permutations | Exact BigInt |
| Fibonacci Generator | First N terms, BigInt, up to 500 |
| Probability Calculator | P(A), P(A and B), P(A or B) |

### Media & More

| Tool | Notes |
|---|---|
| QR Code Generator | — |
| WiFi QR Code Generator | — |
| SVG Placeholder Generator | — |
| Camera Recorder | Needs camera permission |
| Image Resizer / Converter | Canvas PNG/JPG/WebP |
| QR Code Decoder | Upload/camera, vendored jsQR |
| Favicon Generator | Letter favicon, 16 / 32 / 48 px PNG |
| SVG to PNG Converter | Canvas render at chosen size |
| Image Color Picker | Click a pixel for hex / RGB |
| Image Metadata Viewer | Type, size, dimensions only |
| Audio Tone Generator | Web Audio, 20 Hz–20 kHz |
| Placeholder Image Generator | Any size, text, colours, PNG |
| CSS Gradient Generator | Linear / radial, live preview |

### AI & Privacy

| Tool | Notes |
|---|---|
| Prompt Builder | Role/task/context/format template, local only |
| Prompt Improver | Template-based rewrite, no AI service called |
| Token Estimator | Words/chars + ~4 chars/token heuristic, estimate only |
| Context Window Budget Planner | Prompt + output vs window, estimate only |
| LLM Cost Estimator | User-entered $/1M prices, no live prices |
| Chat Transcript Formatter | Raw chat to clean Markdown |
| LLM Output Cleaner | Pattern-based fence/preamble strip |
| JSON Output Extractor | First JSON object/array out of prose |
| Code Block Extractor | Fenced blocks by language |
| Prompt Variable Filler | Fill {{vars}} from a JSON object |
| Few-Shot Example Formatter | input => output lines to a few-shot block |
| System Prompt Generator | Template from purpose/audience/tone |
| AI Response Comparator | Word-level diff, added/removed counts |
| Hallucination Checklist Generator | Verification checklist per claim |
| Citation Formatter | APA/MLA/Chicago |
| Dataset Row Formatter (JSONL) | Example pairs to JSONL rows |
| ChatML Formatter | Chat lines to ChatML / OpenAI messages JSON |
| Prompt Injection Detector | Heuristic scan, not a security guarantee |
| PII Scrubber | Regex redaction, best-effort |
| Secret Scanner | Regex scan for keys/tokens, best-effort |
| Log Sanitizer | Strip IPs/emails/tokens/paths, best-effort |
| Text Anonymizer | List-based name replacement |
| URL Tracker Stripper | Removes utm_/fbclid/gclid/msclkid etc. |
| Text Metadata Viewer | Hidden unicode, positions + code points |
| Zero-Width Character Detector / Remover | U+200B-200D, U+FEFF, U+2060 |
| Unicode Homoglyph Detector | Built-in confusables list, best-effort |
| Prompt Token Optimizer | Local filler/whitespace trim, estimate only |
| Summarization Prompt Builder | Template, local only |
| Translation Prompt Builder | Template, local only |
| Code Review Prompt Builder | Template, local only |
| Image Prompt Builder | Prompt text only, no image generation |
| Negative Prompt Builder | Negative-prompt text only, no image generation |
| Role-Play Prompt Builder | Template, local only |
| Chain-of-Thought Prompt Wrapper | Step-by-step reasoning template |
| RAG Chunk Splitter | Overlapping chunks, chars/words |
| Embedding Text Preparer | Lowercase, strip URLs, dedupe lines |
| Stop Words Remover | Built-in English stop-word list |
| Keyword Extractor | Statistical frequency, stop words excluded |
| Sentiment Word Counter | Lexicon-based counts, not real sentiment AI |
| Text Complexity Estimator | Sentence/word-length score, estimate only |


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
git commit -m "Dev Toolbox — 311 tools, fully offline"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

Then enable Pages as above.

| Version | Size | Upload method |
|---|---|---|
| Single-file `index.html` | ~2.0 MB | Web UI or `git push` |
| Multi-file (`index.html` + `assets/`) | ~434 KB zipped, ~1.03 MB unzipped | Local `git push` (binary fonts included) |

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
- **X.509 Certificate Viewer** — a best-effort DER parser: subject, issuer,
  serial, signature algorithm and validity are shown; extensions, key usage
  and chain / revocation checks are not.
- **JS Beautifier** — a simple formatter, not a full parser: it re-indents
  braces and breaks on semicolons while keeping strings and comments intact.
  Unusual syntax (regex literals with braces, template expressions) may come
  out wrong — verify before use.
- **HTML to Markdown** — a basic converter for clean markup, not a full
  parser; complex or nested HTML may lose structure.
- **OpenAPI / Swagger Validator** — structural check only; it does not
  resolve `$ref`s or validate every schema detail.
- **SSH Key Generator** — the public key line is standard OpenSSH format;
  the private key is exported as PKCS#8 PEM (OpenSSH accepts it directly).
- **Text Summarizer** — a simple extractive heuristic (keyword-scored
  sentences), not AI summarisation.
- **Fake Person / Fake Address / Credit Card Test Numbers / IBAN Generator**
  — test data only: randomly combined names and addresses, Luhn-valid test
  card numbers and check-digit-valid test IBANs. None of these are real
  people, cards or accounts.
- **Image Metadata Viewer** — file name, type, size, dimensions, aspect
  ratio and last-modified date only; it does not parse full EXIF data
  (camera settings, GPS).
- **Business Days Calculator** — Monday–Friday only; public holidays are
  not subtracted.
- **Token Estimator / Context Window Budget Planner / Prompt Token
  Optimizer** — token figures are a heuristic (words + chars, ~4 chars
  per token), not exact BPE tokenization; real counts can differ by
  10–30%.
- **LLM Cost Estimator** — uses the prices you type in; it never fetches
  live prices, so enter current list prices.
- **Prompt Injection Detector / PII Scrubber / Secret Scanner / Log
  Sanitizer / Unicode Homoglyph Detector** — best-effort regex or list
  scans. A clean result is not proof the text is safe, and unusual
  formats can be missed.
- **Text Anonymizer** — only replaces the names you list; it cannot spot
  names you did not supply.
- **Sentiment Word Counter** — counts words from two fixed lists; it is
  not real sentiment AI and misses sarcasm and negation.
- **Keyword Extractor / Text Complexity Estimator / Plain Text to
  Markdown / RTF to Plain Text / LaTeX to Plain Text / Wiki Markup to
  HTML** — statistical or heuristic conversions; check the result before
  use.
- **Shoe Size Converter** — approximate formulas; sizing varies by brand.
- **Salary Calculator** — an estimate using a single tax rate you enter;
  real tax depends on slabs, deductions and location. Not tax advice.
- **Sleep Cycle Calculator** — general guidance on 90-minute cycles;
  not medical advice.
- **Secret Santa Matcher / Pomodoro Timer / Dice Roller / Coin Flipper /
  Rock Paper Scissors** — all local and session-only; nothing is stored.
- **File Hash MD5** — computed on the UTF-8-decoded text of only the first
  1 MiB of the file, so for binary files or files over 1 MiB it will not
  match a published MD5 checksum. SHA-1/256/384/512 are computed correctly
  on the full raw buffer. (Open decision — see FILE-HASH-FIX.md.)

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

311 tools · fully offline · no telemetry · no tracking · sapthesh

</div>
