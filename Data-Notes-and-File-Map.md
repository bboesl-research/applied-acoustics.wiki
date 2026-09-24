# Data Notes and File Map

## Data-Interpretation Cautions and Items to Verify Before Reuse

Several details should be verified before the existing calculations are reused in future work.

**Density values:** Do not treat the literature density values in the prediction workbook as experimentally validated values for these cell samples.

**06/17 cell count:** The cell-count-based volume-fraction calculation uses an assumed cell count rather than the original low measured count. The cell diameters used in that calculation were measured, even if older workbook headings contain the word “assumed.”

**10 mm temperature difference:** The 10 mm water/DMEM reference measurements were collected near 32.9 °C, whereas the 10 mm cell tests were performed around 28-30 °C. The original pilot therefore used an interpolated DMEM value when comparing the carrier fluid with the cell measurements.

**1 mm temperature difference:** The 1 mm water/DMEM measurements were collected near 26-27 °C, whereas the passage 2 cell tests were performed around 24.6-24.9 °C. Direct comparisons should account for this temperature difference.

**Minimum Detectable Difference:** MDD is specific to the experimental dataset and setup. It depends on factors including sample number and measurement variability. The existing MDD values should therefore not be treated as fixed properties of the cells.

## File Map

| File | Setup / purpose | What it contains |
|---|---|---|
| `Microgels To Cells Pilot.docx` | Project recap | Original results summary, limitations, and future ideas |
| `Microgels2Cells.pdf` | Original planning framework | Long-wavelength and dilute-suspension assumptions, MDD framework, and prediction logic |
| `MASTER_DMEM_WATER.xlsx` | 10 mm fluid reference | Water vs. DMEM sound-speed results and detectability |
| `MASTER_HACAT_A431_06_17.xlsx` | 10 mm initial cell testing | Initial HaCaT/A431 tests, density attempts, and cell-count-based volume-fraction estimate |
| `MASTER_HACAT_A431_06_18.xlsx` | 1 mm sample preparation | P2 cell counts, measured diameters, calculated cell volume, target 2.66% volume fraction, and DMEM additions |
| `MASTER_DMEM_WATER_NEW_SETUP.xlsx` | 1 mm fluid reference | Water vs. DMEM results for the short-path setup |
| `MASTER_HACAT2_A431-2_06_18.xlsx` | 1 mm P2 cell testing | Three samples per cell type, sound speed, FWHM, SD, and detectability calculations |
| `longwavelength_assum_and_preditions.xlsx` | 1 mm model checks and predictions | Long-wavelength validation and predicted effect of increasing volume fraction for HaCaT and A431 |
