GBT SDFITS Viewer and Converter for GNU Radio - Version V1.2 BETA - 9 December 2026 (091226)
============================================================================================
Author: Andrew Thornett, Lichfield Radio Observatory - astronomy.me.uk
Feedback and problem reports: contact@astronomy.me.uk

PERMANENT BETA - DISCLAIMER. This is amateur-produced software and it will always stay BETA.
There is no warranty of any kind and no liability is accepted for any damage or loss from its
use; its security cannot be guaranteed. Use it at your own risk, keep backups of your data and
please report problems to contact@astronomy.me.uk. Full text: DISCLAIMER.txt, and the
"About / Disclaimer" tab of the program.
Licence: GNU Affero General Public License version 3 (LICENSE.txt).

GBT_SDFITS_Viewer_V1.2_091226.grc : open in GNU Radio Companion and run. All Python is embedded.
                        Uses the modern Throttle block (blocks_throttle2), so it needs a recent
                        GNU Radio 3.10 release that has that block (it was saved in the 3.10.9
                        file format); current radioconda has it.
                        Needs numpy, matplotlib and PyQt5 (included with radioconda). No astropy needed.
                        Pillow is used for JPG/BMP if present; otherwise Qt writes them.
                        Command line: python3 gbt_sdfits_viewer.py -f yourfile.fits
demo.fits             : small synthetic GBT-format SDFITS test file (total power scan 1,
                        position-switched pair scans 2/3, frequency-switched scan 4).
GBT_SDFITS_Viewer_chat_V1.1.docx : record of the conversation that produced V1.1.
DISCLAIMER.txt, LICENSE.txt : the disclaimer and the licence.

Convert tab
-----------
Converts: the current spectrum, the current waterfall, every scan (calibrated automatically:
TP / PS / FS / Nod), or every filtered row (raw), to any of FITS, PNG, JPG and BMP.
For each output <name>:
  <name>.fits/.png/.jpg/.bmp  the converted product
  <name>.csv                  all SDFITS columns except DATA for each row used, the FITS
                              header keywords, calibration mode and processing applied
  <name>_rawdata.csv          (ticked by default) every raw channel value of every SDFITS row
                              behind the plot - cal on/off, signal/reference, all
                              integrations - one column per row, with frequency columns,
                              followed by the calibrated, smoothed and plotted values. The
                              header lines describe each column and give the Tsys, total
                              power, position and frequency switching formulas.
  <name>_spectrum.csv         (optional) the plotted values with frequency and velocity
FITS outputs are standard images: a 1-D spectrum or 2-D waterfall with a frequency axis
(CTYPE1 = FREQ, RESTFRQ, SPECSYS), readable by DS9, astropy, CLASS etc.

example_outputs/      : what V1.2 produced from demo.fits (position-switched spectrum of
                        scan 2 and the waterfall).

Testing
-------
V1.2 was run outside GNU Radio with Qt (the embedded program: every tab opened, demo.fits
read, all four output formats converted) and its calibrated position-switched spectrum is
identical to V1.1's. The flowgraph itself was not run inside GNU Radio Companion on the build
machine, and the program has not been tried on real GBT archive files - please report how it
behaves.

Version history
---------------
V1.2  (9 Dec 2026) Modern Throttle block (blocks_throttle2) in place of the deprecated one;
      permanent-BETA label in the window title, status line and output files; new
      "About / Disclaimer" tab with the disclaimer, licence and feedback address
      (contact@astronomy.me.uk); DISCLAIMER.txt and LICENSE.txt added; file names now carry
      the version and date (Name_Vx.y_DDMMYY). No change to reading, calibration or conversion.
V1.1  (5 Nov 2026) First versioned release: viewer, GBTIDL-style calibration (TP/PS/FS/Nod),
      waterfall, time series, row data, scan summary, FITS headers, converter to
      FITS/PNG/JPG/BMP with metadata CSV and raw data CSV.
