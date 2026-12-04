# Lessons from the ICOIN 2027 camera-ready

Things that went wrong or nearly did while preparing the final version, and what to do next time.

## Content and integrity
- **Every figure needs a generator and data in the repo.** The old case-study figure was captioned as "a clinical
  scan" but was a synthetic phantom with no script, data or model behind it (written on 16 Sep 2026 together with
  the unused fig3, fig4_cho and fig5, which share the problem). It was replaced by a real audit pair rebuilt with the
  audit's own code (`figures/generate_fig6_case.py`), whose PSNR and residual match the released row.
- **Check every panel, not just every figure.** After the case-study figure was fixed, Fig. 1(a) still showed the same
  kind of synthetic blobs, with numbers from the old rule (z_crit = 1.5). It now reuses crops of the real pair, and
  its numbers come from that pair.
- **One erasure rule everywhere.** The text, a script and the released labels once used different rules (z < 1.5
  vs. the pre-registered z_ref >= 3, z < 2.0 with the PSNR gate). Scripts now assert that they reproduce the
  released labels.
- **Labels inside figures go stale.** The architecture figure kept "QCI 1/65" and thresholds of 1.5 after the text
  was corrected. Re-read figure text whenever the paper's definitions change.

## Building for IEEE
- The paper uses the official IEEE conference template (`\documentclass[conference]{IEEEtran}`, IEEEtran.cls
  V1.8b, the current CTAN release), US Letter, no page numbers, no copyright line, no links or bookmarks.
- **Matplotlib writes Type 3 fonts by default.** Set `plt.rcParams['pdf.fonttype'] = 42` (and `ps.fonttype`) in
  every figure script; check the compiled PDF with PyMuPDF (`page.get_fonts()`), not by eye.
- **Check the page count after every figure or caption change.** A wider figure or a longer caption pushed the paper
  to 7 pages twice; figure width 0.78\textwidth and shorter captions brought it back to 6.

## Tooling on this Windows machine
- **Headless Edge may return before it writes the file.** Poll for the output file after `--screenshot` or
  `--print-to-pdf`.
- **Edge prints draw.io HTML labels as an image**, so the architecture figure is a 3x raster on a PDF page, not
  vector text.
- **Backslashes in `python - <<'EOF'` heredocs are mangled by the shell tool.** Use the Edit tool or a script file
  for any replacement that contains `\n` or LaTeX.
