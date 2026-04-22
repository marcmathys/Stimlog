# Stimlog

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/marcmathys/Stimlog/HEAD?labpath=Stimlog.ipynb)

Interactive viewer for long EKG / stimulation recordings captured at 20 kHz. The notebook loads a multi-million-sample trace and lets you pan and zoom all the way down to individual stimulation pulses without choking the browser.

## What's in here

- `Stimlog.ipynb` — the notebook. Loads data, converts CSV to Parquet on first run, and renders the trace two ways.
- `Stimlog.parquet` — pre-processed data, float32, zstd-compressed. Loads in a couple of seconds.
- `requirements.txt` — Python packages needed to run the notebook.

## Quick start

### Run in the cloud (no install)

Click the Binder link in the repository description. It takes 1-3 minutes to build the environment on first launch, then JupyterLab opens with the notebook ready to run. Press Shift+Enter through the cells.

### Run locally

You'll need Python 3.12 or 3.13. Python 3.14 has a couple of wheel compatibility issues noted further down.

```
git clone <this-repo-url>
cd <repo>
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab Stimlog.ipynb
```

Run the cells top to bottom.

## Working with the data

The repo ships with `Stimlog.parquet`, which is the fast path. The notebook checks for this file first and loads it directly.

If you want to run the notebook against a fresh raw recording instead, drop the original `.csv` next to the notebook, edit the `CSV_FILE` variable in the config cell to match the filename, and delete (or rename) `Stimlog.parquet`. On the next run the notebook will parse the CSV, apply the time-zero shift, downcast to float32, and write a new `Stimlog.parquet` for everyone else.

### Why Parquet?

The raw CSV for a 25-minute recording at 20 kHz is around 860 MB. Parquet with float32 columns and zstd compression takes the same data down to roughly 80 MB, and it loads in seconds instead of minutes.

### Time axis

The recording clock starts well before the event of interest. The config cell has a `TIME_SHIFT_S` constant that sets t = 0 at the trigger point. Change it for a different recording.

## The two visualizations

Both are kept in the notebook. They solve different problems.

**hvplot + datashader (recommended for interactive exploration).** Uses `rasterize=True` to re-aggregate the data on every zoom, so you see the true waveform shape at any scale. Pulls 6M+ points without slowing the browser. Scroll-wheel zooms the time axis, click-drag pans. This is what you want for most inspection work.

**Plotly min/max decimation (good for a static overview or export).** Compresses the whole trace into roughly 100k x/y pairs using per-bucket min/max, then renders with Scattergl. The resulting figure is a self-contained HTML object that embeds cleanly in reports and emails. Caveat: at zoom levels where the bucket size is larger than one stim-pulse period, you'll see zig-zag aliasing instead of square edges. That's an artifact of the decimation, not the signal. Use the hvplot view when you're zooming into stim bursts.

## Known issues

**Python 3.14 and `plotly-resampler`.** `plotly-resampler` depends on `tsdownsample`, which has Rust extensions that don't build on 3.14 yet (PyO3 hasn't bumped support). The hvplot path avoids this entirely, which is why we use it here. If you want to try plotly-resampler later, use a Python 3.13 virtual environment.

**Bokeh plot doesn't zoom interactively.** Make sure `jupyter_bokeh` is installed in the same environment that's running JupyterLab. Without it, Bokeh outputs render as static images. Fix:

```
pip install jupyter_bokeh
```

then fully quit and restart JupyterLab (not just the kernel).

**Plot extends past the data on both sides.** Bokeh auto-pads axes. The notebook sets explicit `xlim` and `padding=0` on the hvplot view to prevent this.

**Large CSV is slow to load the first time.** Expected. Once `Stimlog.parquet` is written, subsequent runs skip the CSV entirely.

## Sharing your own recording

If you have a new CSV you want to process through this same pipeline:

1. Drop the CSV next to the notebook.
2. Edit `CSV_FILE` and `TIME_SHIFT_S` in the config cell.
3. Delete `Stimlog.parquet` so the CSV path runs.
4. Run all cells. A new `Stimlog.parquet` will be written.
5. Commit the new Parquet (if under 100 MB), push, and share the repo link.

For files that don't compress under 100 MB, host the Parquet on Zenodo, OSF, or an S3 bucket and add a small download cell to the notebook that fetches it on first run.
