# Results and Detectability

## Passage 2 Cell Results - 1 mm Setup

**Workbook:** `MASTER_HACAT2_A431-2_06_18.xlsx` [MASTER_HACAT2_A431-2_06_18.xlsx](https://github.com/user-attachments/files/32620978/MASTER_HACAT2_A431-2_06_18.xlsx)

This workbook contains the acoustic testing results for **passage 2 (P2) HaCaT and A431 cells** using the 1 mm setup.

Three samples of each cell type were measured. Mean sound speed, sound-speed standard deviation, FWHM, FWHM standard deviation, and detectability calculations were evaluated.

| Cell type | n | Mean temperature (°C) | Mean sound speed (m/s) | Across-run SD (m/s) | Mean FWHM (kHz) | Across-run FWHM SD (kHz) |
|---|---:|---:|---:|---:|---:|---:|
| HaCaT | 3 | 24.91 | 1408.60 | 2.80 | 60.367 | 0.058 |
| A431 | 3 | 24.62 | 1407.83 | 1.159 | 60.300 | 1.153 |

The observed difference between the mean sound speeds was approximately **0.767 m/s**.

The calculated sound-speed MDD was **9.384 m/s**.

Because the measured difference was much smaller than the MDD, the sound-speed difference between the HaCaT and A431 samples was **not detectable under these test conditions**.

For FWHM, the observed mean difference was approximately **0.067 kHz**, while the calculated MDD was **3.576 kHz**. The FWHM difference was therefore also not detectable.

## Primary Measurement Limitation

Although the 1 mm setup allowed the desired cell concentration to be reached, the short path length reduced the number of usable SFAI peaks to approximately **three**, compared with approximately seven or more in the 10 mm setup.

Because sound speed is determined from the spacing between peaks, having only three usable peaks meant that each sample contained very few independent peak-spacing estimates.

This substantially increased measurement variability.

For example, in one HaCaT sample, the sound speed calculated from the spacing between peaks 1 and 2 was **1416.69 m/s**, while the value calculated from peaks 2 and 3 was **1398.12 m/s**. The resulting within-sample standard deviation was approximately **13.1 m/s**.

The mean within-run sound-speed SD was approximately **12 m/s** for both cell types, which was much larger than the approximately **0.77 m/s** difference between their mean sound speeds.

Therefore, while the 1 mm geometry solved much of the concentration problem, it introduced sufficient measurement variability that the difference between the two cell populations could not be resolved.

## What the Pilot Established

The pilot demonstrated several important points.

The SFAI approach could be implemented using both the 10 mm and 1 mm geometries, but the path length had a major effect on both sample preparation and measurement precision.

The **10 mm setup** provided more usable acoustic peaks and therefore more information for the sound-speed calculation. However, the geometry required too much total fluid volume for the relatively small amount of cells available from the culture plates. This resulted in highly dilute cell suspensions.

The **1 mm setup** reduced the amount of fluid required and made it possible to prepare all passage 2 samples at a consistent volume fraction of approximately **2.66%**.

However, the shorter acoustic path produced only approximately three usable SFAI peaks. The resulting increase in within-sample variability prevented the measured HaCaT/A431 sound-speed difference from exceeding the MDD.

Water and DMEM produced detectable sound-speed differences in both geometries, demonstrating that both systems could resolve acoustic differences when the contrast was sufficiently large.

The measured cell sizes satisfied the **long-wavelength requirement**, allowing the previously developed mixing-law framework to remain applicable from that standpoint.

Density-based volume-fraction estimation was not reliable during this study. The combination of measured cell count and measured cell diameter provided a more practical method for preparing samples at controlled volume fractions.

Overall, the pilot showed that the principal limitation was not simply whether cell suspensions could be acoustically measured. The primary challenge was developing a geometry that simultaneously provides:

1. A sufficiently high and controlled cell volume fraction,
2. A sufficiently long acoustic path to obtain enough usable peaks,
3. Measurement variability low enough to resolve the relatively small sound-speed differences expected between the cell populations.
