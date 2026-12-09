# GBT SDFITS Viewer and Converter for GNU Radio

**Version V1.2 BETA - 9 December 2026 (091226)**  
Reads, displays, calibrates and converts Green Bank Telescope (GBT) SDFITS files - the single-dish FITS format of the Green Bank Observatory - in one GNU Radio flowgraph, with all the Python embedded in the `.grc` file.

Author: **Andrew Thornett**, Lichfield Radio Observatory - [astronomy.me.uk](https://astronomy.me.uk)  
Feedback and problem reports: **contact@astronomy.me.uk**

> **Permanent BETA - disclaimer.** This is amateur-produced software, given free in the hope that it is useful, and it will always stay BETA: no version is ever declared final. There is **no warranty of any kind** and **no liability is accepted** for any damage or loss from its use - to your computer, data or anything else - and its **security cannot be guaranteed**. Use it at your own risk, keep backups of your data, and please report problems to contact@astronomy.me.uk. The full text is in [DISCLAIMER.txt](DISCLAIMER.txt) and on the program's **About / Disclaimer** tab.

**Licence:** free software under the **GNU Affero General Public License version 3** ([LICENSE](LICENSE)).

![A position-switched hydrogen-line spectrum from the demo file](docs/images/example_position_switched_spectrum.png)

## Download

Press the green **Code** button on this page and choose **Download ZIP**, unzip it somewhere you can write to - for example `D:\` or your Documents folder - and open the folder `GBT_SDFITS_Viewer_V1.2_091226`.

| File | What it is |
|---|---|
| `GBT_SDFITS_Viewer_V1.2_091226.grc` | The program. Open it in GNU Radio Companion and press Execute (F6). It uses the modern Throttle block, so it needs a recent GNU Radio 3.10 release (on Windows and macOS install the current [radioconda](https://github.com/ryanvolz/radioconda)). |
| `demo.fits` | A small synthetic GBT-format SDFITS test file: a total power scan (1), a position-switched pair (2 and 3) and a frequency-switched scan (4). |
| `example_outputs` | What V1.2 produced from `demo.fits`: a position-switched spectrum and a waterfall, each as FITS, PNG and CSV files. |
| `README.txt` | The notes that come with the program, with its version history. |
| `DISCLAIMER.txt`, `LICENSE.txt` | The disclaimer and the licence, also inside the download folder. |
| `GBT_SDFITS_Viewer_chat_V1.1.docx` | A record of the conversation with Claude AI in which V1.1 was written. |

It needs numpy, matplotlib and PyQt5, which radioconda includes. astropy is not needed. Pillow is used for JPG and BMP files if it is installed; otherwise Qt writes them.

To open a file, use **Open SDFITS...**, drag a file onto the window, or start the generated program from the command line: `python3 gbt_sdfits_viewer.py -f yourfile.fits`.

## What it does

| Part | What it is for |
|---|---|
| Row list | Every row of the file, filtered by scan, object, IF, polarisation, feed, cal and sig. Click a row to plot it; select several to plot their average. |
| Calibration | In the manner of GBTIDL: total power with Tsys from the noise cal, position switched (it finds the on / off pair itself), frequency switched with or without folding, and nod; the two polarisations can be averaged. |
| Spectrum | Velocity (radio, optical or relativistic), MHz, GHz or channel; topocentric or the file's own velocity frame; rest-frequency override; boxcar and Hanning smoothing; polynomial baseline with line regions marked on the plot; RMS, peak, signal-to-noise and integrated area. |
| Waterfall | All the filtered rows against frequency, with the median bandpass divided out or subtracted. |
| Time series | Total power, Tsys, azimuth and elevation against time. |
| Row data, Scan summary, FITS headers | Every column of the selected row; one line per scan (double-click to calibrate it); the headers and the list of columns. |
| Convert | Writes the current spectrum, the current waterfall, every scan (calibrated automatically) or every filtered row to FITS, PNG, JPG or BMP. |
| About / Disclaimer | The version, the disclaimer, the licence and the feedback address. |

Large files open quickly because the file is read in place, and files with several `SINGLE DISH` tables are merged.

### The files the converter writes

For each output `<name>`:

- `<name>.fits` / `.png` / `.jpg` / `.bmp` - the converted spectrum or waterfall. The FITS files are standard images with a frequency axis, rest frequency and velocity frame in the header, readable by DS9, astropy, CLASS and similar programs.
- `<name>.csv` - every SDFITS column except the data array for each row used, with the FITS header keywords, the calibration mode and the processing applied.
- `<name>_rawdata.csv` - every raw channel value of every SDFITS row behind the plot (cal on and off, signal and reference, every integration), then the calibrated, smoothed and plotted values. Its header lines give the formulas, so the result can be reprocessed independently.
- `<name>_spectrum.csv` (optional) - the plotted values with frequency and velocity.

![A waterfall of the demo file](docs/images/example_waterfall.png)

## Limits and testing

- The calibrated spectra are antenna temperature (Ta); they are not corrected for atmospheric opacity or telescope efficiency.
- Gzipped files (`.fits.gz`) are not read - unzip them first. Variable-length and compressed columns are not supported.
- V1.2 was tested with the synthetic file `demo.fits`, written to the published GBT SDFITS layout: the embedded program was run with Qt outside GNU Radio (every tab, all four output formats), and its calibrated spectrum is identical to V1.1's. The flowgraph was not run inside GNU Radio Companion on the build machine, and the program has not been tried on real GBT archive files. If you try it on files from the GBT archive, please report how it behaves - what worked as well as what did not - to contact@astronomy.me.uk.

## Credits

- The SDFITS format and GBTIDL, whose calibration methods the program follows, are the work of the **Green Bank Observatory**. This program is independent of the observatory and is not endorsed by it.
- Developed with the assistance of Claude AI (Anthropic).

## Version history

The version goes up by 0.1 with every amendment.

- **V1.2** (9 Dec 2026) - the modern Throttle block (blocks_throttle2) in place of the deprecated one; the BETA label in the window title, status line and output files; a new *About / Disclaimer* tab with the disclaimer, licence and feedback address; DISCLAIMER.txt and LICENSE.txt in the download folder; file names carry the version and date. No change to reading, calibration or conversion.
- **V1.1** (5 Nov 2026) - first versioned release: viewer, GBTIDL-style calibration (total power, position switched, frequency switched, nod), waterfall, time series, row data, scan summary, FITS headers, and the converter to FITS / PNG / JPG / BMP with the metadata CSV and the raw data CSV.

---
Lichfield Radio Observatory - Andrew Thornett - [astronomy.me.uk](https://astronomy.me.uk) - contact@astronomy.me.uk
