# Acoustic Measurement Methods

Welcome to the **Acoustic Measurement Methods** wiki.

This wiki documents three acoustic measurement and analysis approaches used in the laboratory:

- [Swept-Frequency Acoustic Interferometry (SFAI)](SFAI)
- [Through-Transmission Ultrasonics](Through-Transmission)
- [Spectral Analysis](Spectral-Analysis)

The goal of these pages is to explain the **measurement principles, experimental logic, signal-processing workflow, practical considerations, and software used in the lab**. These pages are intended to complement the program-specific README files in the repository.

---

## How to Use This Wiki

Each method page is written to answer four questions:

1. **What does the method measure?**
2. **How does the measurement work?**
3. **How is the recorded data converted into a useful result?**
4. **What practical choices can change the result?**

The pages also link the theory back to the software in the repository.

---

## Methods at a Glance

| Method | Primary Input | Main Representation | Typical Result |
|---|---|---|---|
| SFAI | Swept-frequency transmission measurement | Transmission magnitude vs. frequency | Resonance spacing, sound speed, resonance/peak behavior |
| Through Transmission | Excitation and received ultrasonic waveforms | Amplitude vs. time | Time of flight, sound speed, waveform changes over time |
| Spectral Analysis | Recorded time-domain signal | FFT / STFT / spectral descriptors | Frequency content and how it changes over time |

---

## Relationship Between the Methods

These methods answer different questions.

### SFAI

SFAI examines how a sample/container system responds while frequency is swept across a range. The resulting interference spectrum contains repeated resonance features. In a liquid-dominated region, the spacing between consecutive resonances can be related to sound speed.

### Through Transmission

Through-transmission ultrasonics measures the time required for an ultrasonic wave to travel across a known distance through a sample. The received waveform is compared with the excitation/reference waveform, commonly using cross-correlation, to determine time of flight.

### Spectral Analysis

Spectral analysis starts with a time-domain recording and examines the frequencies contained in the signal. The FFT provides a frequency-domain representation, while the STFT shows how that frequency content changes with time. Spectral descriptors provide numerical summaries of the spectrum.

---

## Repository Software

The associated repository contains acquisition and analysis programs for these methods.

```text
SFAI/
├── Bode_SFAI_Automation/
└── SFAI_Analysis/

ThroughTransmission/
├── LabVIEW_TT_Automation/
└── CrossCorrelationAnalysis/

SpectralAnalysis/
├── LabVIEW_Audio_Projects/
└── MATLAB_Analysis/
```

The individual README files in those folders contain detailed instructions for running the programs.

---

## Important Research-Software Note

The software in this repository is a **working research codebase**, not finished commercial software.

The programs and workflows are generally functioning as expected for their intended research use. However:

- bugs or unhandled edge cases may remain;
- hardware or software changes may require modifications;
- some workflows may be inefficient for large datasets;
- analysis assumptions should be checked before applying a program to a new experiment; and
- there is significant room for future improvement.

For example, the current SFAI notebook workflow works for relatively small groups of sweeps but becomes inefficient when a large number of measurements must be processed. The automated Bode acquisition program can generate substantially more data than the original notebook workflow was designed to handle.

### Good Development Practice

When modifying the programs:

- preserve the current known-working version;
- use branches or clearly versioned development copies;
- make small, testable changes;
- use meaningful commit messages;
- document changes to file formats, hardware assumptions, and analysis logic;
- test changes on small or simulated datasets before long experiments;
- verify saved output before leaving automated tests unattended; and
- keep a stable fallback version until a replacement has been thoroughly tested.

The existing code should be treated as a **baseline that can be improved**, not as untouchable software and not as something that should be overwritten without a recovery path.

---

## References

See the [References](References) page for publications and technical sources used throughout this wiki.
