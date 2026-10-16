[Welcome to the martali wiki!](https://github.com/uoxyc/martali/wiki/Home)



<div align="center">

<img src="assets/icon128.png" width="84" height="84" alt="Martali" />

# Martali · მართალი

**Highlight Georgian news, get a grounded fact-check verdict.**

![License](https://img.shields.io/badge/license-MIT-22a35b)
![Chrome](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Gemini%202.5%20Flash-8E75B2?logo=googlegemini&logoColor=white)
![Language](https://img.shields.io/badge/%E1%83%94%E1%83%9C%E1%83%90-%E1%83%A5%E1%83%90%E1%83%A0%E1%83%97%E1%83%A3%E1%83%9A%E1%83%98-E8602C)

</div>

A Chrome extension that fact-checks Georgian news. Select any sentence on a page, click check, and a color-coded verdict appears next to it in Georgian, backed by cited sources. It is a text-based derivative of the "InTruth" live-audio debate checker, re-pointed at Georgian news and rebuilt around highlight-to-check.

## What it does

- **Highlight to check** any sentence on any page (works on news sites and social feeds).
- **Grounded verdicts** in Georgian with the evidence and source links shown in the card.
- **Source neutrality** by design: prefers official statistics and IFCN fact-check organizations over partisan TV.
- **Bring your own free Gemini key.** Serper is optional. Nothing is hardcoded, nothing is stored on a server.

## Verdicts

| Code | Badge (ქართული) | Color |
|------|------------------|-------|
| `TRUE` | მართალია | green |
| `PARTLY_TRUE` | ნაწილობრივ მართალია | teal |
| `MISLEADING` | შეცდომაში შემყვანი | amber |
| `FALSE` | მცდარი | red |
| `UNVERIFIABLE` | ვერ მოწმდება | grey |

## How it works

```
highlight text  ->  check button  ->  background pipeline:
   1. Gemini normalizes the selection into one standalone Georgian claim + a query
   2. Web search (Serper, or Gemini's own Google Search) finds Georgian sources
   3. Gemini judges the claim against those source snippets
->  a verdict card renders next to your selection, color-coded
```

Preferred sources: factcheck.ge, mythdetector.ge, civil.ge, oc-media.org, radiotavisupleba.ge, geostat.ge, 1tv.ge, plus authoritative international outlets. Social and user-generated domains are dropped.

## Install (unpacked)

1. Open `chrome://extensions`
2. Turn on **Developer mode** (top right)
3. **Load unpacked** and select this folder
4. Click the Martali toolbar icon to open the side panel, then paste your key(s)
5. Open a Georgian news page, highlight a factual sentence, click **შეამოწმე**

## Keys

| Key | Required | Where |
|-----|----------|-------|
| Gemini API key | yes | free at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| Serper API key | optional | 2500 free queries at [serper.dev](https://serper.dev) |

Without a Serper key, Martali uses Gemini's built-in Google Search grounding. Both keys live in `chrome.storage.local` on your machine and are sent only to Google and, if set, Serper, and only when you click check.

## Privacy

Nothing leaves the browser until you click check. At that point only the selected sentence, the page title, a small slice of surrounding context, and the page date are sent to find sources. No browsing history, no full-page capture, no analytics, no server.

## Quality

Format pass is not outcome pass. Verdict quality is **not** guaranteed yet. Run [`eval/golden_claims.md`](eval/golden_claims.md), a set of 15 known Georgian claims, to measure how well it actually calls true / false / misleading before trusting it on live news. The optional thumbs rating builds a local accuracy ledger over time (see the history page).

## Roadmap

- **v2 live audio:** capture Georgian TV / stream audio, transcribe with ElevenLabs Scribe v2 Realtime, and feed the same claim to verdict core for real-time overlay verdicts. The pipeline is already written as a reusable `checkClaim()` so v2 only adds an input adapter.

## Project layout

```
manifest.json                 MV3 manifest
src/background/                pipeline, Gemini + Serper calls, source policy, prompts
src/content/                   selection, check button, verdict cards (light, SVG icons)
src/sidepanel/                 key entry + settings (Chrome side panel)
src/options/                   history ledger (export / clear)
eval/golden_claims.md          manual verdict-quality check
assets/                        icons
```

## License

[MIT](LICENSE) © 2026 Andrew Altair
