# Swept-Frequency Acoustic Interferometry (SFAI)

## Equipment Setup Reference: INSERT PDF

A separate **SFAI setup PDF** is available for the practical equipment setup used for this method. It shows how the Bode 100, amplifier, transducers, sample, and associated connections are arranged and includes **demo videos** for setup and operation.

Use that PDF as the hands-on setup reference when preparing the equipment; this wiki page is intended to focus on the measurement method, theory, processing, and practical interpretation.


---

## Overview

**Swept-Frequency Acoustic Interferometry (SFAI)** is a non-destructive acoustic measurement method in which a transmitted signal is stepped across a frequency range and the resulting transmission response is recorded.

In the laboratory implementation documented here, a vector network analyzer such as the **Bode 100** drives one transducer and measures the signal received by a second transducer. When the transducers are coupled to opposite sides of a liquid-filled container, the measured response contains interference and resonance features produced by the coupled transducer–container–sample system.

The spectrum is not simply the response of the liquid alone. It reflects multiple acoustic paths and reflections involving:

- the transmitting transducer;
- the transducer/couplant interface;
- the first container wall;
- the sample or liquid path;
- the opposite container wall; and
- the receiving transducer.

Within portions of the spectrum where the sample path dominates, the resonance features are approximately periodic. Their frequency spacing can be used to estimate sound speed.

---

## Basic Principle

During an SFAI measurement, the excitation frequency is swept through a selected frequency range.

At each frequency, the system records a transmission response. In the current Bode implementation, the primary measurement is **S21 transmission**.

The result is a spectrum of transmission magnitude as a function of frequency:

```text
Transmission
    ^
    |      /\       /\       /\       /\
    |     /  \     /  \     /  \     /  \
    |____/____\___/____\___/____\___/____\____> Frequency
              <--- Δf --->
```

The repeated features arise from constructive and destructive interference within the acoustic path.

---

## Resonance Spacing and Sound Speed

For a liquid-dominated set of resonances, the sound speed is related to the mean spacing between consecutive resonances:

```text
c = 2 L Δf
```

where:

- `c` = sound speed in the sample;
- `L` = acoustic path length through the sample; and
- `Δf` = frequency spacing between adjacent sample-dominated resonances.

In practice, sound speed should generally be calculated from **multiple consecutive spacings**, rather than relying on only one pair of peaks.

If the selected resonance frequencies are:

```text
f1, f2, f3, ..., fn
```

then the adjacent spacings are:

```text
Δf1 = f2 - f1
Δf2 = f3 - f2
...
Δfn-1 = fn - fn-1
```

A mean spacing can then be used to estimate sound speed.

---

## Liquid-Dominated and Wall-Dominated Regions

A container measurement can contain different spectral structures.

The classic SFAI literature describes:

- **closely spaced liquid resonances**, associated primarily with the sample path; and
- broader container-wall-related spectral behavior.

The laboratory data follow the same general idea: the full measured spectrum contains regions where the liquid/sample contribution is more suitable for sound-speed analysis than others.

### Why the Analysis Window Matters

Peak spacing may not be equally stable across the entire sweep.

Changes in:

- attenuation;
- signal-to-noise ratio;
- coupling;
- wall response;
- transducer response; and
- overlapping acoustic contributions

can make some regions less reliable for peak-spacing analysis.

For this reason, a **fixed, experimentally justified analysis window** should be used when comparing a group of measurements.

In the microgel work, a fixed liquid-dominated region was selected and applied consistently across measurements because exploratory changes to the analysis window changed the measured spacing and increased variability.

The specific frequency window used in one experiment should **not automatically be treated as universal**. It depends on the sample, container, transducers, frequency span, and coupled measurement configuration.

---

## Laboratory SFAI Setup

A typical laboratory implementation uses:

```text
Bode 100 / Network Analyzer
            |
            v
   Transmitting Transducer
            |
            v
      Container Wall
            |
            v
         Sample
            |
            v
      Container Wall
            |
            v
    Receiving Transducer
            |
            v
       S21 Spectrum
```

### Example Configuration Used in the Lab

Published and dissertation work from the lab has used configurations including:

- **Bode 100** vector network analyzer;
- transmission/reflection measurement mode;
- **20 MHz longitudinal contact transducers** (V116-RM, Olympus/Evident);
- glass cuvettes with a **10 mm internal acoustic path**;
- transducers mounted on opposite external cuvette walls; and
- temperature measurements collected during testing.

Specific sweep parameters have differed between studies.

Examples include:

- 8–17 MHz sweeps for cured gelatin measurements; and
- 5–15 MHz sweeps for microgel/receiver-bandwidth studies.

Always use the parameters documented for the experiment being reproduced rather than assuming one historical configuration is the required configuration.

---

## Temperature

Sound speed is temperature dependent.

This is particularly important for liquids and soft materials because a temperature change can produce a measurable change in sound speed even when the material itself has not otherwise changed.

Therefore:

- record temperature during SFAI testing whenever sound speed will be compared across measurements;
- avoid comparing samples collected at substantially different temperatures without accounting for temperature effects; and
- document the normalization or correction method used.

Several laboratory studies normalized SFAI sound speed to a reference temperature after recording temperature during acquisition.

---

## Receiver Bandwidth (RBW)

Receiver bandwidth is an important Bode/network-analyzer setting.

Conceptually, RBW controls a trade-off between:

- measurement noise / feature separation; and
- acquisition time.

### Narrower RBW

A narrower RBW generally:

- lowers the effective noise floor;
- improves separation of nearby spectral features; but
- requires longer acquisition time.

### Wider RBW

A wider RBW generally:

- reduces sweep duration; but
- raises the effective noise floor and may reduce the clarity/separability of spectral structure.

The effect is not purely theoretical. Laboratory testing comparing **100, 300, and 1000 Hz RBW** found that acquisition time and repeatability changed with RBW, and the behavior depended on the material being tested.

This means RBW should be treated as an **experimental parameter**, not merely a software convenience.

When comparing conditions, keep RBW consistent unless RBW itself is the variable being investigated.

---

## Number of Points and Frequency Resolution

The number of measured frequency points also affects how finely the spectrum is sampled.

If the sweep spans:

```text
f_start to f_stop
```

using `N` points, the sampled frequency spacing is approximately:

```text
Δf_sample ≈ (f_stop - f_start) / (N - 1)
```

This sampled spacing is different from the **physical resonance spacing** used to calculate sound speed.

If too few frequency points are collected, a resonance center may fall between sampled frequencies and peak localization may become less precise.

Increasing the number of points improves the sampled representation but increases data size and can increase sweep time.

---

## Bode 100 Automation

The repository contains:

```text
SFAI/Bode_SFAI_Automation/BODE_AUTO_v9.vi
```

The program automates repeated Bode 100 measurements so a user does not need to manually start and save each sweep.

The VI:

- communicates with the Bode 100 over TCP/IP;
- configures start and stop frequency;
- sets number of points;
- sets receiver bandwidth;
- sets source power;
- configures S21 measurement;
- repeatedly triggers sweeps;
- retrieves the resulting data;
- displays the current sweep; and
- saves repeated measurements automatically.

This is particularly useful for **long-duration testing**.

See the README inside `Bode_SFAI_Automation` for operating instructions.

---

## SFAI Data Processing in This Repository

The current SFAI analysis workflow is contained in:

```text
SFAI/SFAI_Analysis/
```

and uses three Jupyter notebooks.

### Step 1 — Separate Measurement Columns

```text
step1_column_seperator.ipynb
```

The input structure is:

```text
Frequency | Magnitude 1 | Magnitude 2 | ... | Magnitude N
```

The notebook creates separate frequency–magnitude files for each measurement.

---

### Step 2 — Gaussian Smoothing and Interpolation

```text
step2_gaussian_convolution.ipynb
```

The current workflow applies:

1. Gaussian smoothing;
2. optional scaling;
3. cubic-spline interpolation; and
4. preliminary peak identification.

Interpolation provides a denser mathematical representation of the measured response. It does **not** create new experimental information.

---

### Step 3 — Peak Detection and Width Analysis

```text
step3_peaks_halfwidth.ipynb
```

The user specifies frequency regions to analyze.

The notebook:

- detects peaks;
- records peak frequencies; and
- calculates peak widths using a relative-height method.

The plotted results should always be visually inspected to confirm that the algorithm is detecting the intended resonances.

---

## Sound-Speed Processing Used in Recent Lab Work

More recent SFAI analyses in the lab have used a workflow conceptually similar to:

```text
Measured S21 Spectrum
        |
        v
Select Fixed Liquid-Dominated Frequency Region
        |
        v
Optional Gaussian Smoothing
        |
        v
Optional Cubic-Spline Interpolation
        |
        v
Detect Consecutive Resonance Features
        |
        v
Calculate Adjacent Frequency Spacings
        |
        v
Mean Δf
        |
        v
c = 2LΔf
```

In some datasets, transmission resonances may appear as **valleys rather than upward peaks** depending on the representation and processing path. The important point is to identify the same physical resonance family consistently.

---

## Raw vs. Smoothed Processing

Smoothing can improve peak localization when the measured spectrum contains small fluctuations or noise.

However, smoothing also changes the mathematical representation of the data.

Good practice is to:

- use the same processing parameters across the dataset;
- avoid tuning smoothing settings independently for each sample;
- compare raw and processed spectra when validating a workflow; and
- document the kernel, interpolation method, and analysis window.

A laboratory receiver-bandwidth study used raw and smoothed paths in parallel specifically to distinguish acquisition effects from processing effects.

---

## Peak Selection

Peak selection is one of the most important steps in SFAI analysis.

A peak-detection algorithm may identify:

- the intended sample resonances;
- noise;
- wall-related structure;
- transducer-related structure; or
- secondary features.

For this reason, automated peak detection should not be treated as self-validating.

### Recommended Practice

1. Choose the analysis region using physical and experimental reasoning.
2. Apply consistent detection settings across comparable measurements.
3. Plot the detected peaks on top of the measured spectrum.
4. Verify visually that the intended resonance family is being followed.
5. Examine the variability of the adjacent spacings.
6. Flag measurements with poor within-run spacing consistency.

---

## Measurement Quality Checks

Useful checks include:

### Repeated Measurements

Collect repeated sweeps under unchanged conditions to estimate measurement repeatability.

### Reference Material

Measure a well-characterized reference liquid using the same setup.

A reference measurement can help identify gross setup or analysis problems. It should not automatically be treated as a calibration unless the experiment was explicitly designed as a calibration procedure.

### Within-Run Spacing Variability

If several adjacent resonance spacings are used to calculate one sound-speed estimate, their variability provides a useful indicator of the internal consistency of that run.

### Temperature

Confirm that observed differences are not explained by temperature changes.

---

## Common Sources of Error or Variability

Potential sources include:

- temperature changes;
- incorrect sample path length;
- transducer placement;
- coupling changes;
- container geometry;
- inconsistent sweep settings;
- receiver bandwidth;
- insufficient frequency sampling;
- low signal-to-noise ratio;
- selecting the wrong spectral region;
- incorrect peak detection;
- attenuation that obscures resonances; and
- comparing spectra collected under different configurations.

---

## Strengths of SFAI

SFAI can be useful because it is:

- non-destructive;
- compatible with measurements through container walls;
- sensitive to acoustic properties of liquids and suspensions;
- capable of providing sound-speed information from frequency-domain structure; and
- suitable for repeated measurements and automated acquisition.

---

## Limitations

SFAI results depend on the **entire coupled measurement system**, not only the sample.

The interpretation can therefore be sensitive to:

- wall properties;
- geometry;
- coupling;
- attenuation;
- transducer response;
- frequency span;
- acquisition settings; and
- the spectral window chosen for analysis.

It is important not to assume that a peak-detection rule or frequency window developed for one system will transfer directly to another.

---

## Current Software Status and Future Improvements

The Bode automation VI and current analysis notebooks provide a functioning research workflow.

However, the analysis notebooks were originally designed for relatively small numbers of sweeps. The current README notes that approximately **30–40 sweeps can already require hours of manual/sequential processing**.

Because the automated Bode VI can generate large datasets, future development should consider:

- combining the current notebook stages;
- automatic batch processing;
- reducing repeated disk I/O;
- automated quality-control metrics;
- more robust liquid-region identification;
- automatic plotting/review summaries;
- direct processing of the automated acquisition output; and
- maintaining a reproducible record of processing parameters.

Keep the existing notebooks intact as a known-working baseline while developing a more scalable workflow.

---

## Related Laboratory Work

SFAI has been used in this laboratory for:

- characterization of cured gelatin;
- microgel-suspension sound-speed measurements;
- investigations of mechanically distinct microgel formulations; and
- evaluation of how receiver bandwidth affects sound-speed measurement precision and acquisition time.

See the [References](References) page for the associated publications and source material.
