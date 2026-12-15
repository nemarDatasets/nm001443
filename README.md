[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001443-blue)](https://doi.org/10.82901/nemar.nm001443)

# Human EEG Dataset for Brain-Computer Interface and Meditation

## Overview
This BIDS `raw` electroencephalography (`EEG`) dataset contains all **598** longitudinal sensorimotor-rhythm BCI training sessions across **62** healthy adult participants (**615.52 hours** total recording duration, **269099** BCI cursor trials; 62 scalp EEG channels at `1,000 Hz`, `60 Hz` line frequency) from Stieger et al. (2020, *Cerebral Cortex*).

## Upstream Source Citation & Rights
- **Upstream Figshare title**: Human EEG Dataset for Brain-Computer Interface and Meditation
- **Upstream creators**: James Stieger
- **Pinned Figshare deposit**: DOI `10.6084/m9.figshare.13123148.v1`, Version `1` (https://figshare.com/articles/dataset/Human_EEG_Dataset_for_Brain-Computer_Interface_and_Meditation/13123148)
- **Primary publication**: Stieger, J. R., Engel, S., Jiang, H., Cline, C. C., Kreitzer, M. J., & He, B. (2020). *Mindfulness Improves Brain-Computer Interface Performance by Increasing Control Over Neural Activity in the Alpha Band*. Cerebral Cortex. https://doi.org/10.1093/cercor/bhaa234
- **License**: Creative Commons Attribution 4.0 International (`CC-BY-4.0`)

## Participant Cohort Reconciliation & Converted Files
- **Participant reconciliation**: In Stieger et al. (2020, `10.1093/cercor/bhaa234`), `144` participants were enrolled and `76` completed all experimental requirements; the public Figshare repository `10.6084/m9.figshare.13123148.v1` deposits de-identified raw EEG for **`62` participants** (`S1`–`S62`, `sub-01`–`sub-62`, `7`–`11` sessions per participant, `598` `.mat` files). All **`62`/62** deposited participants and **`598`/598** sessions were converted.
- **Converted**: All `598` `S*_Session_*.mat` recordings (`BCI.data`, 1x450 trial cells per session in microvolts) converted into continuous 24-bit `.bdf` files with anonymized headers (`X X X X`, `Startdate X X X X`, `01.01.85`), `*_channels.tsv`, `*_eeg.json`, `*_events.tsv`, `participants.tsv` (session `date`/`time` metadata scrubbed), and regular-Git 4-file `derivatives/neuralreport/`.
- **Omitted**: `README.pdf` documentation (incorporated into this `README.md`) and raw MATLAB `.mat` containers (retained at `https://figshare.com/articles/dataset/Human_EEG_Dataset_for_Brain-Computer_Interface_and_Meditation/13123148`).

## Ethics Approval
Verbatim from Stieger et al. (2020, `10.1093/cercor/bhaa234`):
> "All participants provided written informed consent and the study was approved by the Institutional Review Boards of the University of Minnesota and Carnegie Mellon University."
