Welcome to the SFR_ChebyFit_example wiki!

# GAMA Quasar Hosts Star Formation - Chebyshev Correction Code

## Purpose

This repository provides a minimal code example to apply Chebyshev polynomial corrections to quasar host galaxy star formation rates (SFRs), aligning CIGALE-derived values to the MAGPHYS baseline. Both CIGALE and MAGPHYS are SED-fitting softwares.
[CIGALE documentation](https://cigale.lam.fr/documentation/ )
[MAGPHYS documentation](https://www.iap.fr/magphys/)

## Key Features

* Use offsets between CIGALE and MAGPHYS SFRs based on control sample of galaxies.
* Fit Chebyshev polynomial to obtain correction function.
* Apply corrections to quasar SFR data.
* Save corrected SFRs for analysis.
* Provide visualizations of the fitted polynomial curve and of the corrected SFR points.

## License
This repository is licensed under the MIT License.

## Workflow Diagram (optional)

``` mathematica
Control Sample SFR offset (CIGALE - MAGPHYS)
        |
        v
 Chebyshev Fit (degree=2)
        |
        v
Apply Correction --> Corrected Quasar SFRs --> saved as output table (with units)
        |
        v
Create plots for visualization
```