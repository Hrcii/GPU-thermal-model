# GPU thermal modelling (first-order)

This repo fits a first-order thermal model to laptop GPU data recorded with
FurMark (load) and HWiNFO (logging). The notebook estimates R, C, and $\tau$
from GPU core power and temperature via ZOH system discretization.

## Files
- `gpu_thermal_fit.ipynb`: data import, preprocessing, fit, and plots.
- `gpu_temp.csv`: raw log data (HWiNFO export).
- `ZOH_DERIVATION.md`: derivation of the zero-order-hold discretization used to connect the continuous model to the sampled data.

## Setup
```bash
pip install -r requirements.txt
```

## Run
Open `gpu_thermal_fit.ipynb` in Jupyter and run all cells top-to-bottom.

## Notes
- The ZOH derivation is written explicitly so the discrete model and parameters are traceable from the continuous thermal model.
