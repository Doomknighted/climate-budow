# Budow Climate Research Portal: ENSO 2026-2027 Analysis

## Abstract
This repository hosts the source code and scientific documentation for the Budow Climate Research Portal. The primary objective of this project is to provide a rigorous, transparent evaluation of the 2026-2027 El Niño-Southern Oscillation (ENSO) transition, synthesizing real-time diagnostic data with peer-reviewed climatological frameworks.

## Scientific Methodology
This research portal employs a methodology focused on distinguishing anthropogenic climate signals from natural interannual variability.

* **Metric Standardization:** We utilize the Relative Oceanic Niño Index (RONI) over traditional absolute indices to isolate the true ENSO signal from global background warming, preventing the inflation of intensity metrics.
* **Subsurface Diagnostics:** Analysis centers on the upper 300m of the Pacific equatorial thermocline, treating this volume as a thermodynamic "battery" for latent energy, rather than relying solely on sea surface temperature (SST) anomalies.
* **Ensemble Verification:** Findings are cross-referenced against ensemble modeling from the National Oceanic and Atmospheric Administration (NOAA) and the European Centre for Medium-Range Weather Forecasts (ECMWF).
* **Exception Analysis:** The research accounts for non-canonical climatological behaviors, specifically the "Klotzbach Exception," acknowledging that extreme Atlantic thermal anomalies may override ENSO-induced wind shear constraints during hurricane seasons.

## Technical Architecture
To ensure data integrity, immutability, and security, this project is built with the following stack:
* **Framework:** [Astro](https://astro.build) (Static Site Generation).
* **Deployment:** [Cloudflare Pages](https://pages.cloudflare.com) (Edge deployment).
* **Accessibility:** Native Web standards, prioritizing zero-dependency rendering for high-performance data visualization.

## Provenance and Citations
All data presented on this platform is derived from verified institutional reporting. Citations are embedded within the markdown research files using standardized footnote syntax to ensure reproducibility.

## Contributing
This is an open-research repository. While the platform is maintained as a personal research initiative, issues regarding data methodology or citations are open for collaborative review.