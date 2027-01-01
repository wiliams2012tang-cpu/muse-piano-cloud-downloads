# Reproduction and listening steps

## Listen now

1. Extract the ZIP into a folder and keep its directory structure.
2. Open `listen.html` in a browser. Pick a version and click **Fantasy reverb** or **Reference**. The controls carry your playback position into the comparison.
3. Open any file in `listen/` for a separate MP3. Each file contains only the piece. The `dream/` folder contains the 24-bit FLAC fantasy variants. The `audio/` folder contains the longer full-diagnostic FLACs. For the piece in a diagnostic file, seek to **0:50**.
4. Read `dream-settings.json` for the effect parameters. Use `results/fantasy.csv` to compare duration, loudness, true peak and stereo readings.

## Reproduce the files

1. Open a terminal in the extracted folder on Debian 13 x86-64. Use Python 3.12 with pip. A system administrator can install the native dependencies with:

   ```bash
   sudo apt-get update
   sudo apt-get install python-is-python3 python3-pip ffmpeg libfluidsynth3 timgm6mb-soundfont libarchive13t64 curl tar build-essential
   ```

2. Run the installer and download the pinned instrument and room files:

   ```bash
   bash install.sh --sfizz
   ```

3. Run all full diagnostic comparisons and export the measures:

   ```bash
   LC_ALL=C.UTF-8 bash run.sh --sfizz
   ```

4. Generate all under-one-minute reference/fantasy preview pairs and fantasy FLACs:

   ```bash
   PYTHONPATH=lib OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python dream_compare.py
   python fantasy_summary.py
   ```

5. Read the full-run measurements, the effect measurements and the event audit in `results/`. Expect 12 diagnostic FLACs, 12 fantasy FLACs and 24 MP3s. All fantasy and reference previews are trimmed to the same musical interval and have the same 0.4 s end fade. Full diagnostic FLACs retain the unshortened tail.
6. To change a single control, copy the existing results to a separate folder, change the relevant setting in `dream-settings.json`, and run one source at a time:

   ```bash
   PYTHONPATH=lib OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 \
     python dream_compare.py audio/Grand-dry.flac
   ```

   The command overwrites that source's preview pair and metrics in the working folder. Re-run `python fantasy_summary.py` to refresh the comparison table.

## Experimental variables

The independent variable across rows is the source piano or the spatial treatment already applied to the baseline. Within each row, the reference and fantasy clip have the same time window, final fade, encoding and target loudness. The fantasy chain uses the same control settings in every row. The intensity of its two reverb returns is set relative to the piano's RMS so a louder starting file does not automatically receive a louder effect.

The fantasy chain combines a gently darkened direct signal, stereo echoes at 468.75 and 703.125 ms, a 55 ms pre-delay, a large hall return at 53% of dry RMS and a band-limited octave shimmer return at 24% of dry RMS. A slow chorus moves the shimmer return. See `dream-settings.json` for the complete parameter values. The measurements assess signal level and repeatability. The listening comparison is the appropriate place to judge how dreamy or clear each version sounds.
