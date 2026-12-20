# Token Pruning & Latency Simulator

An interactive conceptual explainer of multimodal video-AI latency, VRAM, and quality trade-offs.

**This is a synthetic teaching model, not live GPU benchmarks.** Latency, VRAM, throughput, PSNR, the token-retention grid, and the chart all come from invented formulas that run in the browser. No model inference, dataset evaluation, hardware measurement, or API call takes place.

Live site: [https://skwritesstuff.github.io/token-pruning-sandbox/](https://skwritesstuff.github.io/token-pruning-sandbox/)

## What you can change

- **Token pruning ratio:** 0% (dense) to 85% pruned. The default is 65%.
- **Hypothetical temporal window:** 16 to 128 frames, in steps of 16. The default is 64 frames.
- **Precision:** FP16, INT8, or FP4. The default is INT8.
- **Token-retention grid:** a 16×10 canvas. Cyan cells are retained tokens, and dark cells are pruned tokens. The pattern is illustrative; it is not a measured attention map.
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
| `assets/og-preview.png` | 1200×630 dark-theme OpenGraph and Twitter preview image. |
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
