# Token Pruning & Latency Simulator

## Part of AI Path Toolkit

Three free, browser-only tools for career decisions, enterprise AI cost planning and AI experimentation. [Explore all three repositories on GitHub](https://github.com/topics/ai-path-toolkit).

| Purpose | Tool | What it helps with |
| --- | --- | --- |
| **Decide** | [School or Work](https://skwritesstuff.github.io/school-or-work/) · [Source](https://github.com/skwritesstuff/school-or-work) | Compare postgraduate study and industry using priorities, experience and opportunity-cost math. |
| **Forecast** | [Enterprise AI Consumption Forecaster](https://skwritesstuff.github.io/enterprise-ai-consumption-forecaster/) · [Source](https://github.com/skwritesstuff/enterprise-ai-consumption-forecaster) | Model annual commit drawdown, usage-spike overage and mid-term restructures for enterprise AI deals. |
| **Explore** | [Token Pruning Sandbox](https://skwritesstuff.github.io/token-pruning-sandbox/) · [Source](https://github.com/skwritesstuff/token-pruning-sandbox) | Explore synthetic AI performance trade-offs; no live benchmarks or model inference. |

Each app links to both siblings. School or Work and Token Pruning Sandbox share a toolkit bar that highlights the current app and opens siblings in new tabs to keep current drafts open; the forecaster links to both from its footer; no profile text, notes or settings are transferred between tools. Each repository retains its own release and application logic. The common GitHub topic is [`ai-path-toolkit`](https://github.com/topics/ai-path-toolkit).

An interactive conceptual explainer of multimodal video-AI latency, VRAM, and quality trade-offs.

**This is a synthetic teaching model, not live GPU benchmarks.** Latency, VRAM, throughput, PSNR, the token-retention grid, and the chart all come from invented formulas that run in the browser. No model inference, dataset evaluation, hardware measurement, or API call takes place.

Live site: [https://skwritesstuff.github.io/token-pruning-sandbox/](https://skwritesstuff.github.io/token-pruning-sandbox/)

## What you can change

- **Token pruning ratio:** 0% (dense) to 85% pruned. The default is 65%.
- **Hypothetical temporal window:** 16 to 128 frames, in steps of 16. The default is 64 frames.
- **Precision:** FP16, INT8, or FP4. The default is INT8.
- **Token-retention grid:** a 16×10 canvas. Mint cells are retained tokens, and dark cells are pruned tokens. The pattern is illustrative; it is not a measured attention map.
- **Metric cards:** synthetic latency, synthetic PSNR, synthetic VRAM, and synthetic throughput.
- **Pareto trade-off chart:** a Chart.js line chart with latency on the left axis and PSNR on the right axis, across pruning ratios at the current window and precision.
- **Model assumptions and limits:** a collapsible drawer with the formulas and the limits of the model.

## Formulas

The precision multiplier is 1 for FP16, 0.52 for INT8, and 0.28 for FP4. `s` is the pruning percentage, and `f` is the number of frames.

```text
latency (ms) = max(5.2, 58 × (1 − s / 100 × 0.78) × √(f / 64) × multiplier × 0.95)
PSNR (dB)    = max(28, 41.5 − s × 0.065 − precision penalty)
VRAM (GB)    = max(0.6, 8.8 × (1 − s / 100 × 0.72) × multiplier × f / 64)
throughput   = 1000 / latency
```

The PSNR precision penalty is 0 for FP16, 0.3 for INT8, and 1.8 for FP4.

These constants demonstrate how the controls interact. They are not calibrated to a particular model, dataset, or GPU, and they do not predict production performance.

## Why this matters for enterprise video AI

The page includes a short card that connects broadcast and streaming practice, including groups of pictures (GOPs), keyframes, and the balance between bandwidth and quality, to the economics of multimodal inference. Token pruning, temporal context, and numerical precision involve a similar choice between resource cost and retained quality.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | The standalone app, including its styles and simulator script. |
| `assets/og-preview.png` | 1200×630 OpenGraph and Twitter preview image: kept tokens form a play button. |
| `assets/favicon.svg` | Site icon. |
| `.gitignore` | Excludes local files, dependencies, logs, and environment files. |

The page loads two pinned CDN scripts, each with a Subresource Integrity hash:

- [Chart.js 4.4.1](https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.js)
- [Lucide 0.469.0](https://cdn.jsdelivr.net/npm/lucide@0.469.0/dist/umd/lucide.min.js)

Application updates to the page use text and canvas APIs, without parsing HTML strings into the DOM.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

Check the inline simulator script:

```sh
python3 - <<'PY'
from pathlib import Path
import re
html = Path("index.html").read_text()
scripts = [body for attrs, body in re.findall(r"<script\b([^>]*)>(.*?)</script>", html, re.S) if "src=" not in attrs]
Path("/tmp/token-pruning-inline.js").write_text("\n".join(scripts))
PY
node --check /tmp/token-pruning-inline.js
```

## Deployment

GitHub Pages publishes this repository from the `main` branch, using the repository root (`/`), with HTTPS enforced.

The footer links to [School or Work](https://skwritesstuff.github.io/school-or-work/), where an earlier version of this simulator appeared as a separate technical demo.

## Search indexing setup

The page has a self-referencing canonical URL, plus root-level [`robots.txt`](robots.txt) and [`sitemap.xml`](sitemap.xml) files. Keep these absolute URLs in sync if the repository or hosting address changes.

For Google Search Console, add the URL-prefix property `https://skwritesstuff.github.io/token-pruning-sandbox/` and submit `https://skwritesstuff.github.io/token-pruning-sandbox/sitemap.xml`. Ownership verification and sitemap submission are separate from deployment; no Google verification token is bundled. A verified parent property can auto-verify child properties. Otherwise use the HTML tag or file method shown in your Google account, publish the supplied token, and select **Verify**. See [Google’s verification instructions](https://support.google.com/webmasters/answer/9008080).

GitHub project sites live below a path. Google reads robots rules only at `https://skwritesstuff.github.io/robots.txt`, not at this project's `/robots.txt`. The requested project file is supplied for portability, but direct sitemap submission is the reliable setup step for this deployment. See [Google’s robots.txt scope rules](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec). Search indexing is not guaranteed by these files.
