# Microgels to Cells Pilot Study

This Wiki documents the experimental development, results, limitations, and recommended next steps for the **Microgels to Cells pilot study**.

The pilot was designed to determine whether the acoustic framework previously used for microgel suspensions could be extended to cell suspensions. The central question was whether the acoustic framework could detect differences in sound speed between healthy and diseased cell samples.

## Wiki Contents

- [Experimental Progression](Experimental-Progression)
- [Results and Detectability](Results-and-Detectability)
- [Modeling and Predictions](Modeling-and-Predictions)
- [Recommended Next Steps](Recommended-Next-Steps)
- [Microgel Follow-Up Ideas](Microgel-Follow-Up-Ideas)
- [Data Notes and File Map](Data-Notes-and-File-Map)

## Original Framework

The framework relies on several important assumptions and experimental inputs:

- **Long-wavelength regime:** `ka < 1`. The cell radius must be sufficiently small relative to the acoustic wavelength for the long-wavelength approximation to be valid.
- **Dilute-suspension regime:** Cell volume fraction, `φ`, should remain below 10%.
- **Key inputs:** Cell diameter, cell density or a literature estimate, carrier-fluid density, carrier-fluid sound speed, and starting cell volume fraction.
- **Detectability:** The measured or predicted sound-speed difference must exceed the minimum detectable difference (MDD) for the groups to be considered distinguishable.

The original framework proposed that, if detectability was not achieved, detectability could potentially be improved by increasing the number of samples, increasing cell volume fraction while remaining below the 10% dilute-suspension limit, or increasing acoustic contrast by changing the suspension fluid to a cell-safe alternative.

## Experimental Setups

| | |
|---|---|
| **Original setup** | 10 mm acoustic path length |
| **New setup** | 1 mm acoustic path length |
| **Cell samples** | HaCaT and A431 |
| **Primary method** | Swept Frequency Acoustic Interferometry (SFAI) |

The major experimental challenge throughout the pilot was balancing **sample concentration** with **acoustic path length**.

| Feature | 10 mm setup - older | 1 mm setup - new | Practical consequence |
|---|---|---|---|
| Acoustic path length | 10 mm | 1 mm | The 1 mm setup reduced the required sample volume. |
| Usable SFAI peaks | ~7+ peaks | ~3 peaks | The 1 mm setup increased within-sample uncertainty because sound speed was estimated from fewer peak spacings. |
| Main limitation | Cell suspension became too dilute when enough fluid was added to fill the geometry. | Higher concentration was achievable, but measurement variability increased. | The desired setup should use as little sample volume as possible while maintaining enough peaks for stable analysis. |
| Cell volume fraction | Initial cell-count analysis suggested very low concentration. | Samples were standardized to ~2.66%. | The 1 mm geometry addressed concentration but not detectability. |

**Core setup tradeoff:** The 10 mm setup provided more usable peaks but required too much volume for the small quantity of cells available. The 1 mm setup increased cell volume fraction by reducing total volume, but the short path length left only about three usable peaks and therefore increased measurement error.

## Bottom Line

The pilot was intended to determine whether the acoustic framework previously developed for microgel suspensions could be used to detect **sound-speed differences between healthy and diseased cell models**.

The initial 10 mm setup provided a relatively stable acoustic measurement but produced cell suspensions that were too dilute because of the volume required by the geometry.

The 1 mm setup solved much of the concentration problem by allowing the passage 2 samples to be standardized at approximately **2.66% cell volume fraction**, but the shorter path reduced the available acoustic information to approximately three usable SFAI peaks. The resulting measurement variability was substantially larger than the measured difference between HaCaT and A431.

The next stage of the project should therefore focus primarily on developing a geometry that preserves the **small sample-volume requirement of the 1 mm setup while recovering a longer acoustic path and a larger number of usable peaks**. Improved density characterization and temperature-matched fluid references should accompany that setup development.

