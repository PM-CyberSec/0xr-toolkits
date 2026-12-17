<p align="center">
  <img src="assets/banner.svg" alt="0xr-toolkits — offline-first security toolkits" width="100%">
</p>

<p align="center">
  <a href="https://github.com/PM-CyberSec/0xr-toolkits"><img src="https://img.shields.io/badge/repo-0xr--toolkits-18222c?style=flat-square&labelColor=0f161d&logo=github&logoColor=22d3ee" alt="Repository"></a>
  <img src="https://img.shields.io/badge/HTML5-single--file-18222c?style=flat-square&labelColor=0f161d&logo=html5&logoColor=22d3ee" alt="Single-file HTML">
  <img src="https://img.shields.io/badge/dependencies-0-18222c?style=flat-square&labelColor=0f161d&logoColor=22d3ee" alt="Zero dependencies">
  <img src="https://img.shields.io/badge/network-not%20required-18222c?style=flat-square&labelColor=0f161d&logoColor=22d3ee" alt="No network required">
  <img src="https://img.shields.io/badge/themes-9-18222c?style=flat-square&labelColor=0f161d&logoColor=22d3ee" alt="9 themes">
</p>

<h1 align="center">0xr-toolkits</h1>

<p align="center"><b>Three single-file security tools. Open the file. That is the install.</b></p>

<p align="center"><code>user@0xr:~$ ls ./toolkits</code></p>

---

## [ ⟁ ] WHAT THIS IS

`0xr-toolkits` is a small collection of **single-file HTML tools** for security study and day-to-day work. Each tool is one `.html` file with its CSS, JavaScript and icons inlined — open it in a browser and it runs. Nothing is uploaded, nothing is fetched, and there is no build step or package manager in sight.

> Built for the air-gapped lab machine, the locked-down exam laptop, and the phone with no signal.

---

## [ ⚙ ] THE TOOLKITS

| Toolkit | File | In one line |
|---------|------|-------------|
| **Offline Chef** | [`offline-chef.html`](offline-chef.html) | CyberChef-style recipe builder: 49 encode, decode, cipher, hash, extract and text operations. |
| **Networking toolkit** | [`Networking%20toolkit.html`](Networking%20toolkit.html) | Subnetting, VLSM, VLAN tags, MAC/IPv6, IOS config generation, ports and a quiz. |
| **Labtronic 8085** | [`labtronic_8085_kit_Main_Vrickoemnder_patched.html`](labtronic_8085_kit_Main_Vrickoemnder_patched.html) | 8085 microprocessor trainer console with LCD, hex keypad, 7-segment display and GPIO. |

---

## [ 🧪 ] OFFLINE CHEF

A local take on CyberChef. Drop input on the left, stack operations in the middle, read the result on the right. Recipes are JSON, so a chain can be saved, shared and loaded later.

- **49 operations** across 6 categories — Encoding, Ciphers, Hashing, Extract, Text and Data.
- **Chainable recipes.** Drag, reorder, disable or delete steps; bake automatically or on demand.
- **Hashing and entropy.** MD5, SHA-1, SHA-256, SHA-512 and Shannon entropy.
- **IOC helpers.** Extract IPv4 addresses, URLs, emails, domains and hashes; defang and refang in one click.
- **Data utilities.** JSON beautify/minify, JWT decode, Unix time conversion, endianness swap.
- **Recipes as files.** Save and load `.json`, open an input file, copy or download the output.

```text
Input    aHR0cHM6Ly9leGFtcGxlLmNvbQ==
Recipe   From Base64  →  Extract URLs
Output   https://example.com
```

---

## [ 🌐 ] NETWORKING TOOLKIT

A subnetting and Cisco IOS workbench, organised as a sidebar of small tools. Each answer shows the math, not just the result.

**Subnetting**

- **Binary view** — mask, class, address group and bit-level math. Click any IP bit to flip it.
- **FLSM** — equal-size subnets by borrowing bits.
- **VLSM** — right-size a block per network, largest first.
- **Route summarizer** — smallest supernet covering a list of networks, with over-coverage counted.
- **Converter** — IP, decimal, hex, binary, octal and mask conversions.

**Layer 2 and 3**

- **802.1Q tag builder** — build the 4-byte tag and inspect PCP, DEI and VID bits.
- **MAC and IPv6** — colon/dash/Cisco formats, OUI, EUI-64, IPv6 expand/compress and address type.

**Config and CLI**

- **Config generator** — IOS snippets for VLANs, trunks, router-on-a-stick, SSH, DHCP, static routes and extended ACLs.
- **Command reference** — searchable IOS commands grouped by mode.

**Reference**

- **Ports and protocols** — common ports, flagged by whether they are cleartext.
- **Troubleshooting** — layer-by-layer checklist that remembers your progress.
- **Quiz** — eleven questions with instant feedback.

Deep links work too: `Networking toolkit.html#vlsm` opens VLSM directly.

---

## [ 🖥 ] LABTRONIC 8085

A web port of the Labtronic 8085 Microprocessor Trainer, rebuilt as a terminal console. The original hardware design is credited to Labtronic; this port adds Firefox fixes, themes and the signature.

- **Hex keypad and terminal** — enter addresses and data the way you would on the trainer.
- **Board state** — registers (AF, BC, DE, HL, PC, SP), flags (CY, Z, S, P, AC), six 7-segment digits and a 2×16 LCD.
- **Memory view** — hex dump with address jump.
- **Macros** — record a sequence and replay it.
- **Hardware panel** — buzzer test and GPIO LED control.
- **Web Serial bridge** — optional connection to a real board through `localhost:5000` (Chromium browsers with Web Serial).

---

## [ ⚡ ] QUICK START

```bash
git clone https://github.com/PM-CyberSec/0xr-toolkits.git
cd 0xr-toolkits

# No server needed — just open a file
xdg-open "Networking toolkit.html"
```

If your browser is fussy about local files, serve the folder instead:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

---

## [ 🎨 ] THEMES

Every toolkit follows the same brand palette and its own slice of the theme set. Pick one in the header; the choice is remembered per browser. With no choice, the tools follow your system light or dark setting. Offline Chef and the Networking toolkit ship all eight themes; the Labtronic 8085 trainer ships Paper, Paper Dark, SOC, HTB and Neon.

| Theme | Mode | Accent |
|-------|------|--------|
| `Default` | follows system | `#0891b2` / `#22d3ee` |
| `light` | light | `#0891b2` |
| `dark` | dark | `#22d3ee` |
| `paper` | light | `#2b4a8b` |
| `paperdark` | dark | `#8fb0f0` |
| `frost` | light | `#0a7ea4` |
| `soc` | dark | `#00ffcc` |
| `htb` | dark | `#9fef00` |
| `neon` | dark | `#b57cff` |

Brand tokens, in case you want to build on them:

```css
--bg:#0f161d   --panel:#18222c   --ink:#e6ecf1
--muted:#9aabb9  --line:#2c3b49  --accent:#22d3ee
```

---

## [ 🗂 ] REPO LAYOUT

```text
0xr-toolkits/
├── offline-chef.html                    # encode / decode / hash workbench
├── Networking toolkit.html              # subnetting + IOS reference
├── labtronic_8085_kit_Main_Vrickoemnder_patched.html
└── assets/
    ├── banner.svg                       # brand banner used above
    └── logo.svg                         # chip mark
```

---

## [ ⚠ ] NOTES

- **Offline by default.** No analytics, no telemetry, no CDN. The two toolkits that request Google Fonts fall back to system fonts when there is no connection; the Labtronic bridge only talks to `localhost`.
- **Your data stays put.** Input never leaves the browser tab.
- **Modern browser, no framework.** Standard HTML, CSS and JavaScript only. The 8085 trainer includes specific workarounds for Firefox font blocking.
- **Files are meant to be copied.** Drop one on a USB stick, a share or a phone and it still works.

---

<p align="center">
  <img src="assets/logo.svg" width="64" alt="0xr1ck0m3nd3r chip logo"><br>
  <sub><b>0xr-toolkits</b> · PM-CyberSec</sub>
</p>

<p align="center">
  <a href="https://github.com/PM-CyberSec"><img src="https://img.shields.io/badge/by-0xr1ck0m3nd3r-22d3ee?style=flat&labelColor=0f161d" alt="by 0xr1ck0m3nd3r"></a>
</p>
