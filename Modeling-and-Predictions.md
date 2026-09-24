# Modeling and Predictions

**Workbook:** `longwavelength_assum_and_preditions.xlsx` [longwavelength_assum_and_preditions.xlsx](https://github.com/user-attachments/files/32621018/longwavelength_assum_and_preditions.xlsx)

This workbook was used after the 1 mm tests to verify that the measured cell sizes satisfied the long-wavelength assumption and to estimate whether increasing cell volume fraction could produce a detectable change in sound speed.

## Long-Wavelength Requirement

The long-wavelength approximation requires:

`ka < 1`

where `k` is the acoustic wavenumber and `a` is the cell radius.

The condition essentially requires the cells to be sufficiently small relative to the acoustic wavelength.

Measured cell-size information used in the calculation included:

- **A431 overall mean diameter:** approximately 13.94 µm
- **HaCaT overall mean diameter:** approximately 14.34 µm
- **Maximum measured A431 diameter:** 20.8 µm
- **Maximum measured HaCaT diameter:** 20.0 µm

The frequency range evaluated was approximately **7.05-7.70 MHz**, with a carrier-fluid sound speed of approximately **1408 m/s**.

The worst-case calculation used the largest measured cell radius together with the highest analysis frequency.

The resulting maximum values were approximately:

- **A431:** `ka ≈ 0.357`
- **HaCaT:** `ka ≈ 0.344`

Both values are below 1. Therefore, the measured cell sizes satisfied the long-wavelength criterion used by the mixing-law framework for these experiments.

---

## Volume-Fraction Predictions

Separate volume-fraction prediction sheets were created for HaCaT and A431.

The calculations begin from the experimentally tested cell volume fraction of approximately **2.66%** and evaluate how the predicted sound speed of each cell suspension changes as the cell volume fraction is increased, while remaining within the dilute-suspension requirement of:

`φ < 10%`

Unlike the original microgel predictions, these calculations **do not evaluate a change in particle stiffness**. The cell properties are held constant, and the only parameter intentionally varied is the **cell volume fraction**.

The purpose of these calculations is therefore **not to predict the volume fraction at which HaCaT and A431 become distinguishable from one another**. Instead, they estimate how much cell material must be present for the change in the acoustic properties of the **cell-DMEM mixture relative to the suspension bath** to become large enough to exceed the applicable minimum detectable difference (MDD).

In other words, increasing the volume fraction increases the contribution of the cells to the effective acoustic properties of the suspension. The calculation evaluates whether that concentration-dependent change is large enough to be experimentally resolved.

Density values used in these calculations were **reference or literature values**, not validated direct density measurements from the experimental samples. Obtaining reliable cell and DMEM density measurements was difficult during this pilot and remains an important area for future work.

| Cell type | Prediction MDD used | Volume-fraction prediction | Interpretation |
|---|---:|---|---|
| **HaCaT** | 8.67 m/s | The predicted sound-speed change does not reach the MDD within the modeled dilute-suspension range up to 9.9%. | Increasing HaCaT concentration alone was not predicted to produce a sufficiently large acoustic change within the allowable dilute range under the assumptions used. |
| **A431** | 3.59 m/s | The predicted sound-speed change reaches the MDD at approximately **2.94% volume fraction**. | The model predicts that at approximately 2.94% volume fraction, enough A431 cell material is present for the resulting mixture to become acoustically distinguishable from the bath under the assumptions used. |

These calculations are **model-based predictions rather than experimentally validated thresholds** and should not be interpreted as predicting when HaCaT and A431 cells themselves become distinguishable.

The broader significance of these predictions is that, at low cell volume fractions, the acoustic response of the suspension is dominated by the bath and the contribution of the cells is relatively small. Even if HaCaT and A431 have different intrinsic stiffnesses, that difference may therefore be difficult to resolve when too little cell material is present.

As the cell volume fraction increases, the cells contribute more strongly to the effective acoustic properties of the mixture. **Theoretically, if both cell types can be brought to a volume fraction at which their respective suspensions are detectably different from the bath, any intrinsic stiffness difference between HaCaT and A431 may have a greater chance of producing a measurable acoustic difference between the two suspensions.**

However, reaching this concentration-dependent detectability threshold does **not** guarantee that the two cell types will be distinguishable from one another. Whether a difference between HaCaT and A431 can ultimately be detected will depend on the **magnitude of the stiffness difference between the two cell types relative to the experimental measurement variability and MDD**.

In the current predictions, the A431 suspension reached its concentration-dependent detectability threshold at approximately **2.94% volume fraction**, whereas the HaCaT suspension did not reach its MDD within the modeled dilute-suspension range. Therefore, these predictions do not yet identify a common volume fraction at which both cell types are expected to be sufficiently acoustically distinct from the bath to provide favorable conditions for evaluating a possible stiffness-based difference between them.

The prediction workbook should be recalculated if the setup geometry, density values, carrier-fluid properties, sample count, or measurement variability changes.
