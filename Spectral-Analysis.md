# Spectral Analysis

## Equipment Setup Reference

A separate **acoustic monitoring setup PDF** is available for the practical microphone and data-acquisition setup used for this type of measurement. It shows the physical equipment connections and includes **demo videos**, including a demonstration of live signal acquisition and analysis.

Use that PDF as the hands-on setup reference when preparing the equipment; this wiki page is intended to focus on the signal-processing method, theory, descriptors, and interpretation.

---

## Overview

Spectral analysis examines the frequency content of a time-domain signal.

A microphone, accelerometer, pressure sensor, oscilloscope, or other measurement system often records a signal as amplitude versus time:

```text
Amplitude
   ^
   |  /\      /\ /\       /\
   | /  \_/\_/     \_/\__/  \__
   +-----------------------------> Time
```

That representation tells us **when** the signal changes, but it does not directly show which frequencies contribute to the waveform.

A Fourier transform converts the signal into a frequency-domain representation:

```text
Magnitude
   ^
   |        /\          /\
   |   /\  /  \    /\  /  \
   |__/__\/____\__/__\/____\____> Frequency
```

For signals that change with time, a Short-Time Fourier Transform (STFT) provides both time and frequency information.

The tools in this repository were originally developed for **acoustic monitoring of cold spray manufacturing**, but the methods are general and can be applied to many recorded time-domain signals.

---

## Original Research Motivation: Cold Spray Monitoring

The cold spray project investigated whether recorded process sound could provide information about the state of the manufacturing process, particularly the development of **nozzle clogging**.

The research concept was:

```text
Cold Spray Process
        |
        v
Record Acoustic Signal
        |
        v
Time-Domain Waveform
        |
        v
FFT / STFT
        |
        v
Track Changes in Frequency Content
        |
        v
Calculate Spectral Descriptors
        |
        v
Investigate Features Associated With Process Changes
```

The current software should be treated as an **exploratory analysis framework**, not a validated nozzle-clogging detector.

Only a subset of possible spectral descriptors has been implemented in the real-time LabVIEW workflow, and additional experimental work is needed to determine which features are useful.

---

## Time Domain

The time-domain signal is the original measured waveform:

```text
x(t)
```

or, for sampled data:

```text
x[n]
```

Important features visible in the time domain can include:

- amplitude changes;
- transient events;
- clipping;
- periodic behavior;
- bursts;
- drift; and
- obvious noise.

Before performing spectral analysis, always inspect the time-domain data.

A frequency-domain result can be mathematically correct while still being physically misleading if the original signal contains:

- clipping;
- sensor saturation;
- missing data;
- large DC offsets;
- acquisition artifacts; or
- an incorrect sampling rate.

---

## Sampling Rate and Nyquist Frequency

If a signal is sampled at:

```text
Fs samples/second
```

the Nyquist frequency is:

```text
f_Nyquist = Fs / 2
```

A sampled signal cannot uniquely represent frequency content above the Nyquist frequency without aliasing.

Therefore, the sampling rate must be chosen high enough for the frequency range of interest and should be documented with the dataset.

---

## Fast Fourier Transform (FFT)

The Fourier transform decomposes a signal into sinusoidal frequency components.

For sampled data, the discrete Fourier transform is commonly calculated using the **Fast Fourier Transform (FFT)**.

The FFT produces complex values because each frequency component contains both magnitude and phase information.

The magnitude spectrum can be obtained from:

```text
|X[k]| = sqrt(Re(X[k])² + Im(X[k])²)
```

The repository's LabVIEW implementation performs this operation in:

```text
MagnitudeFFT (SubVI).vi
```

---

## Frequency Bins

For an FFT of length `N` collected at sampling rate `Fs`, the nominal bin spacing is:

```text
Δf = Fs / N
```

A longer FFT therefore provides more closely spaced frequency bins when sampling rate is held constant.

However, increasing FFT length usually means analyzing a longer time segment, which changes the trade-off between time and frequency resolution.

The LabVIEW project contains:

```text
FrequencyAtEachBin (SubVI).vi
```

to generate the frequency array corresponding to the FFT.

---

## One-Sided Spectrum

For a real-valued time-domain signal, the FFT contains positive- and negative-frequency components with mirrored information.

For many physical spectral plots, only the non-negative-frequency half is retained.

The repository's LabVIEW implementation uses:

```text
PositiveSpectralValues (SubVI).vi
```

to construct the positive-frequency representation while handling the DC and Nyquist bins separately.

---

## Windowing

The FFT assumes the analyzed segment repeats periodically.

If the beginning and end of a finite signal segment do not join smoothly, the discontinuity creates **spectral leakage**, spreading energy across neighboring frequencies.

A window function tapers the data before the FFT to control this effect.

Common windows in the repository include:

- Rectangular;
- Hann/Hanning;
- Hamming;
- Blackman;
- Blackman-Harris;
- Flat Top; and
- other related windows.

### Rectangular

Equivalent to applying little or no taper.

It preserves the signal within the frame but often produces more leakage when the frame does not contain an integer number of cycles.

### Hann

A commonly used general-purpose window with reduced edge discontinuity and a useful compromise between leakage and frequency resolution.

### Hamming

Similar to Hann but with different sidelobe behavior.

### Blackman / Blackman-Harris

Provide stronger sidelobe suppression at the cost of a wider main lobe.

---

## Window Choice Changes the Spectrum

Window functions change:

- spectral leakage;
- peak width;
- amplitude behavior;
- coherent gain;
- equivalent noise bandwidth; and
- the resulting spectral descriptors.

Therefore, descriptor values calculated using different window settings should not automatically be compared as though the analysis were identical.

When comparing experimental conditions, keep framing and window settings consistent unless they are intentionally being studied.

---

## Short-Time Fourier Transform (STFT)

A single FFT describes the frequency content of one signal segment.

For a signal whose frequency content changes with time, one FFT may hide that evolution.

The **Short-Time Fourier Transform (STFT)** divides the signal into a sequence of shorter, often overlapping frames and calculates a spectrum for each frame.

Conceptually:

```text
Time Signal
|-------------------------------|

Frame 1
|------|

   Frame 2
   |------|

      Frame 3
      |------|

         ...
```

Each frame produces one spectrum.

Placing those spectra in time order produces a time-frequency representation.

---

## The Time-Frequency Trade-Off

STFT settings create an unavoidable trade-off.

### Shorter Windows

Provide:

- better time localization;
- faster tracking of transient changes;

but:

- poorer frequency resolution.

### Longer Windows

Provide:

- better frequency resolution;

but:

- poorer localization of rapid changes.

There is no universally correct window length. It depends on the physical process and the question being asked.

---

## Overlap

Adjacent STFT windows can overlap.

For example, 50% overlap means that each new frame begins halfway through the previous frame.

Increasing overlap:

- gives more closely spaced estimates in time;
- can make descriptor trends appear smoother; but
- increases computation and produces more strongly related neighboring frames.

The MATLAB app allows overlap to be entered explicitly in milliseconds.

The LabVIEW cold-spray implementation uses overlapping rolling windows in its STFT workflow.

---

## Spectrum Representations

Different applications may use:

- magnitude spectrum;
- power spectrum; or
- power spectral density (PSD).

These are related but are not interchangeable.

When comparing results, document which representation was used because descriptor values or plotted amplitudes may depend on that choice.

---

## Sound Pressure Level

For calibrated acoustic pressure data, sound pressure level is commonly referenced to:

```text
p_ref = 20 µPa
```

and calculated as:

```text
SPL = 20 log10(p / p_ref)
```

The LabVIEW project contains:

```text
Pa2dBSPL (SubVI).vi
```

for conversion of the positive-frequency acoustic pressure spectrum to dB SPL.

Absolute SPL interpretation requires correct sensor calibration and scaling throughout the acquisition chain.

---

# Spectral Descriptors

Spectral descriptors reduce a spectrum to one or more numerical features.

This is useful when a complete spectrum is too large or complex to compare directly over time.

The descriptor value is only meaningful in the context of:

- the spectrum representation;
- the frequency range;
- the framing parameters; and
- the preprocessing used.

---

## Spectral Centroid

Spectral centroid is a magnitude-weighted average frequency.

Conceptually:

```text
             Σ f[k] M[k]
Centroid = ---------------
               Σ M[k]
```

where:

- `f[k]` = frequency of bin `k`;
- `M[k]` = magnitude or other selected spectral weighting.

It is often described as the "center of mass" of the spectrum.

A shift in centroid indicates that the distribution of spectral content has shifted toward higher or lower frequencies.

The LabVIEW project implements centroid using:

```text
SpectralCentroid (SubVI).vi
```

---

## Spectral Spread

Spectral spread describes how widely spectral content is distributed around the centroid.

Conceptually:

```text
Spread = sqrt(
    Σ [(f[k] - Centroid)² M[k]]
    ----------------------------
             Σ M[k]
)
```

A larger spread indicates a broader distribution around the centroid.

The LabVIEW project implements this using:

```text
SpectralSpread (SubVI).vi
```

---

## Additional Descriptors

The MATLAB spectral-analysis app contains a broader set of descriptors, including:

- spectral centroid;
- spectral spread;
- spectral skewness;
- spectral kurtosis;
- spectral entropy;
- spectral flatness;
- spectral crest;
- spectral flux;
- spectral slope;
- spectral decrease; and
- spectral rolloff.

These descriptors summarize different aspects of the spectrum.

### Important

A descriptor should not be selected only because it produces a visually interesting curve.

Its usefulness must be evaluated experimentally:

- Is it repeatable?
- Does it change with the physical condition of interest?
- Does it remain stable when the condition is unchanged?
- Is the change larger than measurement variability?
- Is it robust to reasonable analysis choices?
- Does it respond to confounding factors such as overall amplitude or unrelated noise?

---

## Frequency Bands

A descriptor calculated over the entire available spectrum may hide behavior that occurs only in one frequency region.

The MATLAB app supports descriptor calculations across multiple frequency bands.

Band-specific analysis can be useful when:

- a process change primarily affects one frequency range;
- low-frequency machinery noise dominates the full spectrum;
- one band contains the strongest process-related signal; or
- different physical mechanisms occupy different spectral regions.

Frequency bands should be selected using experimental reasoning rather than repeatedly adjusted until a desired result appears.

---

## Baseline Comparisons

The LabVIEW cold-spray program includes baseline centroid and spread calculations.

A baseline can provide a reference for tracking how descriptors change after a selected initial period.

A baseline comparison can be useful, but it does not by itself establish the physical cause of the change.

For example, a descriptor could change because of:

- nozzle condition;
- source level;
- microphone position;
- background machinery;
- temperature;
- spray parameters; or
- another process disturbance.

Experimental controls are required to connect a descriptor change to a physical mechanism.

---

# Software in This Repository

## LabVIEW Real-Time / Acquisition-Side Tool

```text
SpectralAnalysis/LabVIEW_Audio_Projects/
```

Main VI:

```text
MicrophoneColdSpray_Complete_Descriptors_v10.vi
```

The program can:

- acquire real microphone data;
- generate simulated test signals;
- display the time-domain waveform;
- maintain a rolling buffer;
- calculate FFT magnitude;
- generate a positive-frequency spectrum;
- calculate a rolling STFT;
- calculate spectral centroid and spread;
- establish baseline descriptor values; and
- save collected data.

Supporting SubVIs separate the individual calculations.

See the folder README for implementation and operating details.

---

## MATLAB Offline Analysis Tool

```text
SpectralAnalysis/MATLAB_Analysis/Time2FreqDomainAnalysis.mlapp
```

The MATLAB app is intended for flexible analysis of saved time-domain data.

It allows the user to vary:

- spectrum type;
- window function;
- window length;
- overlap;
- frequency bands; and
- descriptor.

This makes the MATLAB app particularly useful for exploring which analysis choices and descriptors may be useful before implementing a smaller subset in a real-time system.

---

## Relationship Between the Two Programs

The programs address the same broad analysis problem but serve different purposes.

### LabVIEW

Best suited for:

- live acquisition;
- rolling processing;
- real-time visualization;
- testing a limited set of descriptors during acquisition.

### MATLAB

Best suited for:

- offline exploration;
- comparing framing settings;
- testing many descriptors;
- examining saved datasets in more detail.

A reasonable research workflow is:

```text
Record Data
    |
    v
Explore Many Analysis Choices Offline
    |
    v
Identify Promising Features
    |
    v
Validate Experimentally
    |
    v
Implement Selected Features in Real-Time Workflow
```

---

# Using Simulated Signals

The LabVIEW program includes simulated signals so the processing chain can be tested without the DAQ hardware.

Known input frequencies are useful for checking:

- FFT peak location;
- frequency-bin mapping;
- STFT behavior;
- descriptor response; and
- whether a code modification broke the expected processing.

Whenever possible, validate software changes with controlled signals before relying on experimental data.

---

# Practical Considerations

## Keep Framing Settings Consistent

If two descriptor curves were calculated using different:

- window functions;
- window lengths;
- overlaps;
- FFT lengths; or
- frequency bands,

they are not directly equivalent analyses.

---

## Check Units and Calibration

If the input is interpreted as pressure in Pascals, confirm that the acquisition chain actually provides calibrated pressure values.

Otherwise:

- relative spectral analysis may still be useful;
- absolute SPL values may not be physically meaningful.

---

## Watch for Aliasing

Frequency content above Nyquist can fold into the measured spectrum if the acquisition is not properly band-limited.

---

## Watch for Clipping

Clipping creates artificial harmonics and can strongly alter spectral descriptors.

---

## Do Not Over-Interpret Descriptor Changes

A descriptor is a compressed numerical summary of a spectrum.

It is not a physical diagnosis by itself.

For cold spray, changes in centroid, spread, or other descriptors must be experimentally connected to known nozzle conditions before they can be considered useful indicators of clogging.

---

# Current Software Status and Future Improvements

The spectral-analysis tools are functioning as exploratory research software.

They are intentionally not presented as a finished detection system.

Future work could include:

- experimentally identifying the most useful descriptors;
- adding validated descriptors to the LabVIEW implementation;
- automated comparison of descriptor sensitivity and repeatability;
- improved multi-channel TDMS support;
- automatic loading of sampling-rate metadata;
- standardized frequency-band definitions;
- improved calibration handling;
- automated artifact/clipping checks;
- model-based or statistical classification after sufficient labeled data exist; and
- better integration between acquisition and offline analysis.

Maintain the current working applications as stable baselines while developing new versions.

---

## Related Software

- `SpectralAnalysis/LabVIEW_Audio_Projects/`
- `SpectralAnalysis/MATLAB_Analysis/`

See the [References](References) page for background sources and laboratory context.
