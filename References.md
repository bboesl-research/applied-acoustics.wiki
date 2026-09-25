# References

This page lists key sources used to develop the **Acoustic Measurement Analysis Methods** wiki.

The list includes both laboratory work and broader technical references. Individual project README files may contain additional implementation-specific information.

---

## Swept-Frequency Acoustic Interferometry (SFAI)

1. **Sinha, D. N., & Kaduchak, G.**  
   *Noninvasive Determination of Sound Speed and Attenuation in Chemical Warfare Agents.*  
   Chapter in *Handbook of Elastic Properties of Solids, Liquids, and Gases*. Academic Press, 2001.  
   This chapter provides foundational SFAI theory, including resonance structure, liquid-peak spacing, and sound-speed determination.

2. **Bracho Perez, V., Seisdedos, G., Dickerson, D. A., Pantea, C., Davis, E. S., Rockward, T., & Boesl, B.**  
   *Foundational insights into the mechanical and molecular evolution of porcine skin gelatin during gelation.*  
   **Polymer Testing**, 159, 109194, 2026.  
   DOI: https://doi.org/10.1016/j.polymertesting.2026.109194

3. **Bracho Perez, V., Seisdedos, G., Dickerson, D. A., Pantea, C., Davis, E. S., Rockward, T., & Boesl, B.**  
   *Sound Speed Detection of Disease-Relevant Mechanical Changes in Microgel Suspensions: A Proof-of-Concept for Liquid Biopsy.*  
   Soon to be published.

4. **Bracho Perez, V., Seisdedos, G., Pantea, C., Davis, E. S., Rockward, T., Dickerson, D. A., & Boesl, B.**  
   *Investigating the Effects of Receiver Bandwidth on Sound Speed Measurements Across Materials.*  
   Manuscript under review.

---

## Through-Transmission Ultrasonics

5. **Seisdedos, G., Viamontes, E., Salazar, E., Pantea, C., Davis, E. S., Rockward, T., & Boesl, B.**  
   *Real-time non-destructive characterization of epoxy resin curing kinetics and mechanical response for enhanced manufacturing quality control.*  
   **Polymer Testing**, 143, 108678, 2025.  
   DOI: https://doi.org/10.1016/j.polymertesting.2024.108678

6. **Caluk, N., Seisdedos, G., & Azizinamini, A.**  
   *Destructive and non-destructive testing of potential lunar polymer concrete for future lunar habitable infrastructure.*  
   **Construction and Building Materials**, 405, 133395, 2023.  
   DOI: https://doi.org/10.1016/j.conbuildmat.2023.133395

7. **Seisdedos, G., Viamontes, E., Salazar, E., Ontiveros, M., Pantea, C., Davis, E. S., Rockward, T., McDaniel, D., & Boesl, B.**  
   *Assessment and Non-Destructive Evaluation of the Influence of Residual Solvent on a Two-Part Epoxy-Based Adhesive Using Ultrasonics.*  
   **Applied Sciences**, 13(6), 3883, 2023.  
   DOI: https://doi.org/10.3390/app13063883

8. **Seisdedos, G.**  
   *Non-Destructive Evaluation of Polymeric Materials Using Ultrasonics and Magneto-Electric Nanoparticles.*  
   Ph.D. dissertation, Florida International University, 2023.  
   FIU Digital Commons: https://digitalcommons.fiu.edu/record/14000

9. **Bracho Perez, V., Seisdedos, G., Dickerson, D. A., Pantea, C., Davis, E. S., Rockward, T., & Boesl, B.**  
   *Foundational insights into the mechanical and molecular evolution of porcine skin gelatin during gelation.*  
   **Polymer Testing**, 159, 109194, 2026.  
   DOI: https://doi.org/10.1016/j.polymertesting.2026.109194

---

## Laboratory Software / Internal Technical Material

8. **WaveTutor**  
   Laboratory educational software and reference material covering ultrasonic wave modes, sound-speed measurement, signal alignment, and cross-correlation.

9. **BODE_AUTO_v9.vi**  
   LabVIEW automation for repeated Bode 100 S21 sweeps.

10. **SFAI Analysis Notebooks**  
    `step1_column_seperator.ipynb`  
    `step2_gaussian_convolution.ipynb`  
    `step3_peaks_halfwidth.ipynb`

11. **MDO32_2-2-Channel_V2.vi**  
    LabVIEW automation for repeated four-channel through-transmission waveform acquisition with temperature measurement.

12. **CrossCorrelationApp.mlapp**  
    MATLAB application for cleaning repeated waveform datasets, removing front-end artifacts, cross-correlating received signals with an excitation/reference waveform, and calculating sound speed.

13. **MicrophoneColdSpray_Complete_Descriptors_v10.vi**  
    LabVIEW application for live time-domain acquisition, FFT/STFT processing, and spectral centroid/spread tracking.

14. **Time2FreqDomainAnalysis.mlapp**  
    MATLAB application for offline time/frequency analysis and exploration of multiple spectral descriptors.

---

## Spectral Analysis and MATLAB Documentation

The following MathWorks documentation pages are useful technical references for the spectral-analysis methods used in this repository. In addition to documenting the MATLAB implementations, several of these pages provide equations, examples, and references to the original signal-processing literature.

15. **MathWorks.**  
    *Basic Spectral Analysis.* MATLAB Documentation.  
    https://www.mathworks.com/help/matlab/math/basic-spectral-analysis.html  
    Useful overview of the relationship between sampled time-domain data, the FFT, amplitude and power spectra, frequency resolution, and construction of a frequency axis.

16. **MathWorks.**  
    *fft — Fast Fourier Transform.* MATLAB Documentation.  
    https://www.mathworks.com/help/matlab/ref/fft.html  
    Reference for MATLAB's FFT implementation and the discrete Fourier transform used to convert sampled time-domain signals to the frequency domain.

17. **MathWorks.**  
    *stft — Short-Time Fourier Transform.* MATLAB Documentation.  
    https://www.mathworks.com/help/signal/ref/stft.html  
    Reference for STFT computation, including window length, overlap, FFT length, time-frequency resolution, and one-sided/two-sided frequency representations.

18. **MathWorks.**  
    *spectrogram — Spectrogram Using Short-Time Fourier Transform.* MATLAB Documentation.  
    https://www.mathworks.com/help/signal/ref/spectrogram.html  
    Describes spectrogram calculation from overlapping windowed signal segments and the relationship between the spectrogram and STFT.

19. **MathWorks.**  
    *Spectral Descriptors.* Audio Toolbox Documentation.  
    https://www.mathworks.com/help/audio/ug/spectral-descriptors.html  
    Provides definitions, equations, interpretation, examples, and literature references for spectral descriptors used to summarize the shape and evolution of a spectrum.

20. **MathWorks.**  
    *spectralCentroid — Spectral Centroid for Audio Signals and Auditory Spectrograms.* MATLAB Documentation.  
    https://www.mathworks.com/help/audio/ref/spectralcentroid.html  
    Defines spectral centroid as a frequency-weighted spectral mean and provides the equation used in MATLAB.

21. **MathWorks.**  
    *spectralSpread — Spectral Spread for Audio Signals and Auditory Spectrograms.* MATLAB Documentation.  
    https://www.mathworks.com/help/audio/ref/spectralspread.html  
    Defines spectral spread as the weighted dispersion of spectral content around the centroid.

22. **MathWorks.**  
    *spectralSkewness — Spectral Skewness for Signals and Spectrograms.* MATLAB Documentation.  
    https://www.mathworks.com/help/signal/ref/spectralskewness.html  
    Defines the normalized third spectral moment used to describe asymmetry of the spectral distribution.

23. **MathWorks.**  
    *spectralKurtosis — Spectral Kurtosis for Signals and Spectrograms.* MATLAB Documentation.  
    https://www.mathworks.com/help/signal/ref/spectralkurtosis.html  
    Documents spectral kurtosis and its use for identifying nonstationary or non-Gaussian spectral behavior.

24. **MathWorks.**  
    *spectralEntropy — Spectral Entropy for Signals and Spectrograms.* MATLAB Documentation.  
    https://www.mathworks.com/help/signal/ref/spectralentropy.html  
    Describes spectral entropy using the normalized spectral power distribution and Shannon entropy.

25. **MathWorks.**  
    *spectralFlatness — Spectral Flatness for Signals and Spectrograms.* MATLAB Documentation.  
    https://www.mathworks.com/help/signal/ref/spectralflatness.html  
    Defines spectral flatness using the ratio of geometric to arithmetic spectral means.

26. **MathWorks.**  
    *spectralFlux — Spectral Flux for Audio Signals and Auditory Spectrograms.* MATLAB Documentation.  
    https://www.mathworks.com/help/audio/ref/spectralflux.html  
    Describes spectral flux as a measure of change in the spectrum between successive analysis frames.

27. **MathWorks.**  
    *spectralRolloffPoint — Spectral Rolloff Point for Audio Signals and Auditory Spectrograms.* MATLAB Documentation.  
    https://www.mathworks.com/help/audio/ref/spectralrolloffpoint.html  
    Documents the frequency below which a specified proportion of the spectral energy is contained.

28. **MathWorks.**  
    *audioFeatureExtractor — Streamline Audio Feature Extraction.* MATLAB Documentation.  
    https://www.mathworks.com/help/audio/ref/audiofeatureextractor.html  
    Useful reference for extracting multiple spectral descriptors under a common framing, windowing, overlap, and spectral-representation configuration.

### Useful Sources Cited by the MATLAB Documentation

The MathWorks spectral-descriptor documentation also points to foundational sources that are useful when a primary or methodological citation is preferred over software documentation.

29. **Peeters, G.**  
    *A Large Set of Audio Features for Sound Description (Similarity and Classification) in the CUIDADO Project.* IRCAM Technical Report, 2004.  
    Frequently cited by the MathWorks documentation for spectral centroid, spread, skewness, kurtosis, and related descriptors.

30. **Johnston, J. D.**  
    “Transform Coding of Audio Signals Using Perceptual Noise Criteria.” *IEEE Journal on Selected Areas in Communications*, 6(2), 314–323, 1988.  
    Cited by the MathWorks documentation for spectral flatness.

31. **Antoni, J.**  
    “The Spectral Kurtosis: A Useful Tool for Characterising Non-Stationary Signals.” *Mechanical Systems and Signal Processing*, 20(2), 282–307, 2006.  
    Cited by the MathWorks documentation for spectral kurtosis.

32. **Misra, H., Ikbal, S., Bourlard, H., & Hermansky, H.**  
    “Spectral Entropy Based Feature for Robust ASR.” *Proceedings of the IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP)*, 2004.  
    Cited by the MathWorks documentation as a methodological reference for spectral entropy.

---

## Notes on Use

These references document several different experiments and configurations.

Values such as:

- transducer frequency;
- frequency sweep range;
- receiver bandwidth;
- sample path length;
- excitation burst;
- analysis frequency window; and
- temperature-normalization method

should be treated as **experiment-specific unless explicitly established otherwise**.

Use the configuration documented for the experiment being reproduced rather than copying parameters from another study solely because the same acoustic method was used.
