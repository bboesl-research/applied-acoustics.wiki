# Experimental Progression

## 1. Fluid Reference Test - 10 mm Setup

**Workbook:** `MASTER_DMEM_WATER.xlsx` [MASTER_DMEM_WATER.xlsx](https://github.com/user-attachments/files/32620831/MASTER_DMEM_WATER.xlsx)

Water and DMEM were tested using the **10 mm setup** at approximately 32 °C to determine whether the system could resolve a sound-speed difference between two fluids.

| Material | n | Mean temperature (°C) | Mean sound speed (m/s) | Across-run SD (m/s) |
|---|---:|---:|---:|---:|
| DMEM | 3 | 32.89 | 1519.47 | 0.70 |
| Water | 3 | 32.84 | 1503.53 | 1.89 |

The mean sound-speed difference was **15.93 m/s**, while the calculated MDD was **6.24 m/s**. Therefore, the difference in sound speed between water and DMEM was detectable under these test conditions.

The FWHM difference was not detectable: the measured difference was approximately **0.067 kHz**, compared with an MDD of **0.715 kHz**.

These results confirmed that the 10 mm setup was capable of resolving a sufficiently large sound-speed difference between fluids.

---

## 2. Initial Cell Test - 10 mm Setup, 06/17

**Workbook:** `MASTER_HACAT_A431_06_17.xlsx`[MASTER_HACAT_A431_06_17.xlsx](https://github.com/user-attachments/files/32620844/MASTER_HACAT_A431_06_17.xlsx)


One HaCaT sample and one A431 sample were tested using the 10 mm setup. The workbook also documents the attempts to determine cell volume fraction from density measurements and the later shift to a cell-count-based estimate.

The acoustic results were:

- **HaCaT:** mean sound speed = **1493.8 m/s**, summary SD ≈ **2.3 m/s**, mean test temperature ≈ **29.92 °C**
- **A431:** mean sound speed = **1490.6 m/s**, summary SD ≈ **2.1 m/s**, mean test temperature ≈ **28.14 °C**

The DMEM sound speed used for the calculations was an extrapolated value of **1506.0 m/s**, selected for comparison at approximately the cell-test temperature.

### Density and Volume-Fraction Attempts

An initial goal was to determine cell volume fraction using measured densities. However, the experimental density measurements were not considered reliable.

Literature cell-density values were therefore evaluated together with the measured DMEM density. These calculations produced unrealistically high volume fractions.

Literature sources reported higher DMEM density values than the experimentally measured value, so the calculations were repeated using literature DMEM density together with the measured mixture density. The resulting volume fractions were still not physically reasonable.

Because the density-based approach did not provide useful estimates, volume fraction was also estimated using cell count and measured cell diameter.

An **assumed cell count of 7.5 million cells** was used for this estimate because the initially measured count was considered too low to be representative. The cell diameters used in these calculations were measured rather than assumed.

The resulting estimated volume fractions were approximately:

- **HaCaT:** 1.22%
- **A431:** 1.40%

Because the assumed cell count was intentionally higher than the original measured count, the actual initial suspensions may have been even more dilute.

### Interpretation

The very low estimated cell concentration was identified as a likely reason that the 10 mm setup did not produce a clear acoustic difference between the HaCaT and A431 cell populations.

---

## 3. Why the Setup Was Changed

The amount of cell material obtained from the culture plates was very small, corresponding to approximately **0.004-0.008 mL of cell volume**.

Because the 10 mm setup required considerably more total fluid volume, adding enough DMEM to fill the measurement geometry rapidly diluted the samples.

The setup was therefore redesigned to use a **1 mm acoustic path length**. The shorter geometry reduced the total sample volume required and made it possible to prepare suspensions with substantially higher and more consistent cell volume fractions.

---

## 4. Passage 2 Cell Preparation for the 1 mm Setup - 06/18

**Workbook:** `MASTER_HACAT_A431_06_18.xlsx` [MASTER_HACAT_A431_06_18.xlsx](https://github.com/user-attachments/files/32620853/MASTER_HACAT_A431_06_18.xlsx)

This workbook contains the **cell count, measured cell diameter, and volume-fraction calculations for passage 2 (P2) HaCaT and A431 cells** prepared for testing with the 1 mm setup.

Measured cell counts and diameters were used to estimate the total cell volume present in each sample.

The first HaCaT sample was prepared by adding **0.300 mL of DMEM**. The resulting volume fraction, **2.6609%**, was then used as the target volume fraction for every remaining sample.

For each subsequent sample, the amount of DMEM required was calculated so that its final cell volume fraction matched that of the first sample.

| Sample | Cell count | Mean diameter (µm) | Target volume fraction | DMEM added (mL) |
|---|---:|---:|---:|---:|
| HaCaT 1 | 4,500,000 | 15.155 | 2.6609% | 0.3000 |
| A431 1 | 3,000,000 | 14.290 | 2.6609% | 0.1677 |
| HaCaT 2 | 3,800,000 | 14.548 | 2.6609% | 0.2241 |
| A431 2 | 2,800,000 | 14.155 | 2.6609% | 0.1521 |
| HaCaT 3 | 4,900,000 | 13.310 | 2.6609% | 0.2213 |
| A431 3 | 4,000,000 | 13.387 | 2.6609% | 0.1838 |

This procedure provided a consistent volume fraction across samples despite differences in cell count and cell size. This was an important procedural improvement relative to the initial 10 mm experiments because it allowed the acoustic results to be compared at approximately the same cell concentration.

---

## 5. Fluid Reference Test - 1 mm Setup

**Workbook:** `MASTER_DMEM_WATER_NEW_SETUP.xlsx` [MASTER_DMEM_WATER_NEW_SETUP.xlsx](https://github.com/user-attachments/files/32620861/MASTER_DMEM_WATER_NEW_SETUP.xlsx)

Water and DMEM were retested using the **1 mm setup** to determine whether the shorter path-length geometry could still resolve a measurable sound-speed difference between fluids.

| Material | n | Mean temperature (°C) | Mean sound speed (m/s) | Across-run SD (m/s) |
|---|---:|---:|---:|---:|
| DMEM | 3 | 27.13 | 1411.07 | 0.38 |
| Water | 3 | 26.06 | 1401.37 | 0.31 |

The mean sound-speed difference was approximately **9.70 m/s**, while the calculated MDD was **1.51 m/s**. Therefore, the difference between water and DMEM was detectable with the 1 mm setup.

The FWHM difference was not detectable. The measured difference was approximately **0.733 kHz**, compared with an MDD of **1.559 kHz**.

These results demonstrated that the 1 mm setup could still resolve a sufficiently large sound-speed difference despite the reduced acoustic path length.

**Temperature caution:** The fluid-reference measurements were collected around 26-27 °C, whereas the cell measurements were collected around 24.6-24.9 °C. Future comparisons should use temperature-matched carrier-fluid measurements or an appropriate temperature correction or interpolation.

---

## 6. Passage 2 Cell Testing - 1 mm Setup

**Workbook:** `MASTER_HACAT2_A431-2_06_18.xlsx` [MASTER_HACAT2_A431-2_06_18.xlsx](https://github.com/user-attachments/files/32620938/MASTER_HACAT2_A431-2_06_18.xlsx)

The complete acoustic results and detectability calculations are summarized on the [Results and Detectability](Results-and-Detectability) page.
