# Through-Transmission Ultrasonics

## Equipment Setup Reference: INSERT PDF

A separate **through-transmission setup PDF** is available for the practical equipment setup used for this method. It shows how to configure and connect the function generator, oscilloscope, transducers, sample, trigger connection, USB data collection, and optional power-amplifier setup, and it includes **demo videos**.

Use that PDF as the hands-on setup reference when preparing the equipment; this wiki page is intended to focus on the measurement method, theory, processing, and practical interpretation.

---

## Overview

**Through-transmission ultrasonics** measures an acoustic wave after it has propagated through a specimen.

A typical setup places:

- a transmitting transducer on one side of the sample; and
- a receiving transducer on the opposite side.

A function generator produces the excitation signal, the transmitter converts the electrical excitation into an ultrasonic wave, the wave propagates through the sample, and the receiver converts the transmitted wave back into an electrical signal that can be recorded by an oscilloscope.

```text
Function Generator
       |
       v
 Transmitting
  Transducer
       |
       v
   [ SAMPLE ]
       |
       v
  Receiving
  Transducer
       |
       v
  Oscilloscope
```

When the sample thickness is known, the measured travel time can be used to determine sound speed.

---

## Time of Flight and Sound Speed

The basic relationship is:

```text
c = d / t
```

where:

- `c` = sound speed;
- `d` = propagation distance through the material; and
- `t` = travel time through the material.

The simple equation is straightforward, but accurately estimating `t` is the central signal-processing problem.

---

## Excitation and Received Waveforms

The recorded data normally include:

- an excitation/reference waveform; and
- one or more received waveforms.

The received waveform is delayed relative to the excitation because the acoustic wave must propagate through the transducers, interfaces, fixtures/container walls when present, and sample.

The received waveform may also differ in:

- amplitude;
- shape;
- phase;
- noise level; and
- frequency content

because of attenuation, dispersion, coupling, reflections, and the sample itself.

---

## Example Laboratory Setup

One laboratory implementation used:

- Tektronix AFG31000 arbitrary function generator;
- a **1.5 MHz**, **10 V** sine burst;
- a **5-cycle Tukey-windowed** excitation with cosine fraction `r = 0.4`;
- two **2.25 MHz longitudinal contact transducers** (V133-RM, Olympus);
- Tektronix MDO32 oscilloscope acquisition; and
- repeated automated waveform collection.

For gelatin curing experiments, the transducers were positioned on opposite sides of the sample mold and the oscilloscope recorded repeated waveforms during gelation.

This is one experimental implementation, not a universal configuration. Excitation frequency, number of cycles, transducer frequency, geometry, and repetition interval should be selected for the material and experiment.

---

## Longitudinal and Shear Waves

### Longitudinal Waves

In a longitudinal wave, particle motion is parallel to the direction of propagation.

For an isotropic solid:

```text
V_L = sqrt((K + 4G/3) / ρ)
```

where:

- `K` = bulk modulus;
- `G` = shear modulus; and
- `ρ` = density.

Longitudinal waves can propagate through solids and fluids.

### Shear Waves

In a shear wave, particle motion is perpendicular to the direction of propagation.

For an isotropic solid:

```text
V_S = sqrt(G / ρ)
```

Fluids do not support static shear rigidity in the same way as solids, so conventional bulk shear waves do not propagate through liquids.

The current through-transmission workflows in this repository are primarily associated with **longitudinal-wave measurements**.

---

## Why Cross-Correlation Is Used

A simple approach to travel-time measurement would be to pick one visible peak in the excitation and the corresponding peak in the received waveform.

This can work, but it is vulnerable to:

- noise;
- amplitude changes;
- distorted pulse shapes;
- ambiguous cycles; and
- accidentally choosing different cycles in the two signals.

Cross-correlation instead compares the **overall waveform shapes** while shifting one signal relative to the other.

For continuous signals, the concept can be written as:

```text
R_er(τ) = ∫ e(t) r(t + τ) dt
```

where:

- `e(t)` = excitation/reference signal;
- `r(t)` = received signal; and
- `τ` = time shift.

For sampled signals, the operation is performed discretely by shifting one waveform sample-by-sample and calculating the similarity at each lag.

The lag associated with a strong correlation peak represents a time shift where the waveforms align well.

---

## Cross-Correlation Workflow

A simplified workflow is:

```text
Excitation Waveform --------\
                              > Cross-Correlation -> Correlation vs. Lag
Received Waveform ----------/
                                      |
                                      v
                               Select/Track Peak
                                      |
                                      v
                                  Time of Flight
                                      |
                                      v
                                  Sound Speed
```

If the selected correlation index is `i` and the sampling rate is `Fs`:

```text
TOF = i / Fs
```

after applying the exact lag/index convention used by the analysis program.

Then:

```text
c = d / TOF
```

---

## Periodic Waveforms and Cycle Ambiguity

Ultrasonic bursts contain multiple cycles.

As a result, the cross-correlation can contain several nearby peaks separated approximately by one wave period.

Selecting the wrong neighboring peak shifts the estimated travel time by approximately:

```text
T = 1 / f
```

where `f` is the excitation frequency.

This is why a result can look numerically stable yet still be physically incorrect if the wrong cycle is tracked.

The analysis app in this repository includes **Cycle Offset** options so neighboring correlation peaks can be evaluated when needed.

Selection should be based on:

- physical plausibility;
- continuity over time;
- knowledge of the specimen thickness;
- expected sound-speed range; and
- consistency with the experiment.

---

## Front-End Artifact Removal

Real oscilloscope recordings can contain a large electrical or transducer artifact near the beginning of the record.

If this artifact is stronger than the true received ultrasonic packet, cross-correlation may lock onto the artifact instead of the transmitted signal.

The current MATLAB app therefore includes an interactive preprocessing step.

The user:

1. views representative waveforms across the dataset;
2. identifies the index where the front-end artifact ends;
3. confirms that cutoff; and
4. allows the program to zero the waveform from the beginning of the record through the selected index.

The remainder of the received waveform is preserved.

This is intentionally a **front-end removal**, not an automatically generated two-sided signal window.

---

## Corrections for Non-Sample Travel Time

The raw measured delay may include propagation through material other than the sample itself.

Examples include:

- transducer wear plates;
- container or mold walls;
- couplants;
- fixtures; and
- other known acoustic layers.

If the goal is sound speed of the sample alone, the relevant non-sample delays must be accounted for.

In the gelatin work, the measured travel time was corrected for the transducer wear plate and the SLA mold walls so that the remaining time corresponded to propagation through the gelatin sample.

The exact correction is setup-specific and must be documented for each experiment.

---

## Temperature Effects

Sound speed can change with temperature.

This matters especially when:

- the sample heats or cools during a test;
- material changes and temperature changes occur simultaneously; or
- measurements collected at different times are compared quantitatively.

### Example: Gelatin Curing

The gelatin samples began warm and cooled toward room temperature during gelation.

Because both gelation and temperature influence sound speed, raw sound-speed changes could not automatically be attributed to curing.

The lab therefore performed additional temperature-focused measurements on fully cured samples to estimate the temperature contribution separately.

The important general lesson is:

> If temperature changes during the experiment, record it and determine whether it needs to be modeled, corrected, normalized, or otherwise included in the interpretation.

---

## Automated Through-Transmission Acquisition

The repository contains:

```text
ThroughTransmission/LabVIEW_TT_Automation/MDO32_2-2-Channel_V2.vi
```

The VI automates repeated oscilloscope waveform saving while temperature is measured.

The current implementation uses two oscilloscopes and up to four saved waveform channels:

```text
MDO32_1 CH1 -> waveform_ch1_<iteration>.isf
MDO32_1 CH2 -> waveform_ch2_<iteration>.isf
MDO32_2 CH1 -> waveform_ch3_<iteration>.isf
MDO32_2 CH2 -> waveform_ch4_<iteration>.isf
```

The purpose is to support long-duration experiments without requiring a user to manually save every waveform.

See the README in `LabVIEW_TT_Automation` for hardware and operating instructions.

---

## Cross-Correlation Analysis App

The repository contains:

```text
ThroughTransmission/CrossCorrelationAnalysis/CrossCorrelationApp.mlapp
```

The application:

- reads repeated Tektronix waveform files;
- cleans the dataset so channels contain matching test numbers;
- allows interactive removal of front-end artifacts;
- cross-correlates received signals with the excitation/reference waveform;
- identifies and tracks correlation peaks;
- calculates time of flight;
- calculates sound speed; and
- saves processed results.

Supporting files include:

```text
cross_correlation.m
file_number_cleaning.m
isf_analysis_region_selection_V2.m
isfread.m
wfm3read.m
crosscorr_parseV3.m
```

---

## Matching Measurements Across Channels

Long-duration acquisition can occasionally produce a missing waveform in one channel.

For example:

```text
CH1: 1 2 3 4 5
CH2: 1 2   4 5
```

Test `3` cannot be compared consistently across the two channels.

The current cleaning workflow identifies measurement numbers that are missing from any channel and removes those unmatched tests from the **copied clean dataset** before analysis.

The raw experimental data should always be retained separately.

---

## Sampling Rate

The sampling rate determines the time represented by one sample:

```text
Δt = 1 / Fs
```

where `Fs` is the sampling rate.

If time of flight is based on a discrete sample index, the sampling interval places a fundamental scale on timing resolution.

The correct sampling rate must therefore be supplied to the analysis.

Do not assume the sampling rate from filename, waveform length, or prior experiments. Verify it from the oscilloscope waveform metadata or acquisition configuration.

---

## Sample Thickness

Sound speed is proportional to the distance used in:

```text
c = d/t
```

An incorrect thickness directly produces an incorrect sound speed.

Use the relevant acoustic path length, not simply a nominal specimen dimension that does not correspond to the actual propagation path.

Document:

- sample thickness;
- whether container walls are included or corrected;
- whether a fixture path is present; and
- any other layer included in the measured delay.

---

## Coupling and Alignment

Through-transmission measurements can be sensitive to:

- transducer alignment;
- contact pressure;
- couplant thickness;
- transducer movement;
- sample geometry; and
- changes in the acoustic path.

Poor alignment or changing coupling can alter amplitude and waveform shape and can also make the correlation response less reliable.

For longitudinal measurements, align the transducers as consistently as possible across the sample thickness.

---

## Related Work From the Lab

Through-transmission ultrasonics has been used in the lab for real-time monitoring of material evolution.

Examples include:

### Gelatin Gelation

Through-transmission measurements were used to track sound speed during gelatin curing, alongside FTIR and temperature measurements.

### Epoxy Cure Monitoring

Seisdedos and coauthors used through-transmission ultrasonics to monitor epoxy curing and compare acoustic changes with complementary material-characterization methods.

These applications illustrate why through transmission is useful for time-dependent materials: repeated sound-speed measurements can provide a non-destructive indicator of changes in the acoustic/mechanical response during cure.

See the [References](References) page.

---

## Practical Quality Checks

Before analyzing a long dataset:

- inspect several raw waveforms from the beginning, middle, and end;
- confirm the expected transmitted packet is present;
- verify that the sampling rate is correct;
- confirm sample thickness values;
- inspect the front-end artifact;
- verify that correlation peaks are physically plausible;
- check for cycle switching;
- plot sound speed over time and look for discontinuous jumps;
- verify matching measurement numbers across channels; and
- compare the result with temperature and experimental notes.

---

## Common Failure Modes

### Wrong Correlation Peak

Produces a travel-time shift of approximately one or more waveform cycles.

### Front-End Artifact Dominates

The strongest correlation may represent electrical/feedthrough noise rather than the transmitted wave.

### Missing Channel Files

Measurements may become misaligned across samples/channels.

### Incorrect Sampling Rate

Directly changes the calculated time axis and sound speed.

### Incorrect Thickness

Directly scales sound speed.

### Unaccounted Fixture/Wall Delay

The calculated speed may represent the complete acoustic path rather than the sample alone.

### Temperature Drift

Can create real sound-speed changes unrelated to the material phenomenon of interest.

---

## Current Software Status and Future Improvements

The current acquisition and analysis software provides a working research workflow.

Future improvements could include:

- automatic reading of sampling rate and timing metadata;
- more robust file synchronization;
- automated front-end artifact detection with manual override;
- better correlation-peak confidence metrics;
- automated detection of cycle switching;
- explicit support for experiment-specific path corrections;
- integrated temperature alignment;
- improved provenance/version tracking; and
- automated quality-control reports.

Changes should be developed against copies/branches while preserving the current known-working workflow as a fallback.
