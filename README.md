# Hateful Meme Detector — Desktop Demo Setup

A native Tkinter GUI for your live panel presentation. No browser, no server.

## What's in it

- **Live Demo tab** — upload a meme, get a real prediction from your trained model
- **Project Metrics tab** — a table and chart of every experiment result from the project
  (all CLIP/SigLIP/AltCLIP runs, the MAMI merge comparisons, and the final ensemble)

## 1. Install dependencies

```
pip install -r requirements.txt
```

`tkinter` itself ships with Python on Windows and macOS. On Linux, if `python app.py`
complains it's missing, install it separately:
```
sudo apt-get install python3-tk
```

## 2. Get your checkpoint files into this folder

You need **at least one** of these two files sitting in the same folder as `app.py`:

| File name (exact) | What it is | Required? |
|---|---|---|
| `altclip_mami_best.pt` | Your best model — AltCLIP+MAMI, 0.7627 dev AUROC | Needed for the default "best accuracy" option |
| `clip_best.pt` | Fast fallback — CLIP, ~0.70 dev AUROC | Optional, but strongly recommended as a backup in case AltCLIP is too slow on your laptop |

Just copy them from wherever you downloaded them earlier and rename if needed to match exactly.

## 3. Run it

```
python app.py
```

The window opens **maximized** and is fully resizable, like any normal desktop app.

**To go true fullscreen** (borderless, useful when projecting): press **F11**, or click the
"⛶ Fullscreen" button in the top bar. Press **F11** or **Esc** again to exit fullscreen back to
a normal window.

## 4. Test it BEFORE your presentation — this matters

The very first prediction with each model is slower than every prediction after it, because
that's when the model actually loads into memory (and, for AltCLIP, downloads ~3.5GB the very
first time ever — after that it's cached locally and won't re-download).

**Do this at least once, today, before you're in front of the panel:**
1. Launch the app, select a test image, click Classify with **AltCLIP+MAMI** selected.
2. Time how long the first prediction takes on your actual laptop.
3. If it's comfortably fast (under ~15-20 seconds) — great, use it as your primary demo model.
4. If it's uncomfortably slow, switch the dropdown to **CLIP** for the live demo instead —
   noticeably faster, and still a legitimate, working result (~0.70 AUROC) worth showing.
5. Either way, run a second prediction to confirm it's fast afterward (proves the "first load is
   slow, then it's fine" behavior, so you're not caught off guard mid-demo).
6. Click over to the **Project Metrics** tab once, too, just to confirm the chart renders
   correctly on your machine (needs `matplotlib` installed).

## How to use it live

1. **Select Meme Image** — browse to any meme image file (jpg/png).
2. Either type a caption manually in the text box, or click **Auto-extract text (OCR)** to pull
   text directly from the image (OCR takes a few seconds, especially the first time it runs).
3. Pick a model from the dropdown.
4. Click **Classify** — result appears on the right: HATEFUL / NOT HATEFUL, with the raw
   probability and the decision threshold used (0.38, tuned from your project's threshold
   experiment rather than the naive 0.5 default).
5. Switch to the **Project Metrics** tab any time to show the panel your full results table
   and comparison chart across every architecture you tested.

## Troubleshooting

- **"FileNotFoundError: 'altclip_mami_best.pt' not found"** — the checkpoint isn't in the same
  folder as `app.py`, or the filename doesn't match exactly (check for typos/extra characters).
- **First AltCLIP prediction seems frozen** — it's not frozen, it's downloading/loading a large
  model. The status text under the Classify button will say so. Give it a minute; this is exactly
  why you should test beforehand rather than discovering it live.
- **OCR extracts garbled or wrong text** — expected on stylized meme fonts sometimes; you can
  always edit the caption box manually before classifying, OCR is just a convenience shortcut.
- **Chart doesn't appear on the Metrics tab** — `matplotlib` isn't installed; run
  `pip install matplotlib` and restart the app. The rest of the app works fine without it, you'll
  just see a message instead of the chart.
- **Window looks blurry on a high-DPI display** — the app already sets Windows DPI-awareness on
  startup, which should fix this; if it still looks off, try right-clicking the Python shortcut →
  Properties → Compatibility → "Override high DPI scaling" → System.

