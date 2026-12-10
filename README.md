# VLEO Molecular Turbine Lab

Offline-first scientific simulator for an integrated adaptive molecular turbine surface in Very Low Earth Orbit.

- **Mission Mode:** closed flush surface for a reduced drag-area design target.
- **Deorbit Mode:** one-way deployed surface that lowers ballistic coefficient and accelerates passive orbital decay.
- **Baseline:** 280 km with 0.25× / 1× / 4× atmospheric-density scenarios.
- Includes tested browser physics, a bounded scenario deorbit estimator, local 3D assets, evidence exports, and offline documentation.

## Run

Open the live simulator: https://vleo-molecular-lab.observantbench16.chatgpt.site

For offline operation, use the packaged local Node server. ES modules should not be opened directly through `file://`.

## Scientific boundary

This is a reduced-order engineering scenario, not flight validation. Closed/open `CdA` values are design assumptions pending DSMC/CFD and experimental testing. The turbine is treated as an integrated spacecraft surface, not externally added hardware.
