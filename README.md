# Data underlying the publication: Establishing the Role of Elbow Muscles by Evaluating Muscle Activation and Co-contraction Levels at Maximal External Rotation in Fastball Pitching

## Overview

BIDS-EMG (`BIDS 1.9.0`, `DatasetType: raw`) conversion of the surface electromyography (EMG) recordings from **version 3** of the 4TU.ResearchData dataset (`doi:10.4121/17021966.v3`, https://data.4tu.nl/articles/dataset/17021966/3, licensed under `CC-BY-NC-4.0`) accompanying van Trigt, Galjee, Hoozemans, van der Helm, and Veeger (2021, *Frontiers in Sports and Active Living*, `doi:10.3389/fspor.2021.698592`).

## Citation

- **Dataset (`SourceDatasets`):** Bart van Trigt, Dirkjan H. E. J. Veeger, and Frans C. T. van der Helm (2021). "Data underlying the publication: Establishing the Role of Elbow Muscles by Evaluating Muscle Activation and Co-contraction Levels at Maximal External Rotation in Fastball Pitching" 4TU.ResearchData, version 3 (`2021-12-10`), `https://doi.org/10.4121/17021966.v3` (https://data.4tu.nl/articles/dataset/17021966/3).
- **Associated publication:** Bart van Trigt, Eva Galjee, Marco J. M. Hoozemans, Frans C. T. van der Helm, and Dirkjan H. E. J. Veeger (2021). Establishing the Role of Elbow Muscles by Evaluating Muscle Activation and Co-contraction Levels at Maximal External Rotation in Fastball Pitching. *Frontiers in Sports and Active Living*, 3, 698592. https://doi.org/10.3389/fspor.2021.698592.

## Exact 4TU.ResearchData version and modality scope

- **Converted version (`10.4121/17021966.v3`, `2021-12-10`):** Across the 4TU.ResearchData version history of `10.4121/17021966`, version 1 (`2021-12-07`) contained `EMGData.zip` (`399.5 MB`) and `Kinematics.zip` (`16.27 GB`), version 2 (`2021-12-07`) added the updated `EMGData_v2.zip` (`610,035,352` bytes, `md5: 617fab6e99cec392736eb3d569f7fc7d`) plus `README.rtf`/`README.txt`, and **version 3 (`10.4121/17021966.v3`, `2021-12-10`)** superseded `EMGData.zip` to retain `EMGData_v2.zip`, `Kinematics.zip`, `README.rtf`, and `README.txt`. Note that 4TU.ResearchData also hosts a separate earlier 2020 article/record without video, whereas this deposit converts **`EMGData_v2.zip` from `10.4121/17021966.v3`**.
- **Converted surface EMG recordings (`22` `.bdf` files, `11` of `11` pitchers):** All `11` uninjured male baseball pitchers (`sub-01` through `sub-11` in `participants.tsv`) and both EMG tasks from the upstream `EMGData_v2.zip` release (archive itself not shipped in the BIDS tree) were converted into `22` continuous BDF files (`5.1561` hours total):
  - `task-mvc` (`11` recordings): maximum voluntary contraction trials.
  - `task-fastball` (`11` recordings): `15` fastball pitches per pitcher.
- **Omitted upstream modality (`Kinematics.zip`):** The `16.27 GB` `Kinematics.zip` archive containing `240 Hz` high-speed video recordings of the baseball pitches (and the `1,133`-byte `README.rtf`/`README.txt` wrappers) was omitted because video recordings of participants are outside the de-identified electrophysiological scope of this BIDS-EMG deposit; `Kinematics.zip` remains available at `https://doi.org/10.4121/17021966.v3`.

## Acquisition and conversion details

- **Hardware and channels (`2000.0 Hz`):** Recorded at `2000.0 Hz` with a 16-bit Plux Biosignals **BioPlux** system (`25–500 Hz` analog hardware bandpass filter, gain `506`, bipolar active surface electrodes, `50 Hz` power line). Each `.bdf` recording contains `8` channels: `6` elbow muscles (`FPM` flexor pronator mass, `PT` pronator teres, `ESM` extensor supinator mass, `Anc` anconeus, `TricLa` triceps brachii lateralis, `Bic` biceps brachii), `1` shoulder muscle (`Pec` pectoralis major), and `1` `MISC` optical LED synchronization channel (`LED`) in `*_channels.tsv`.
- **ADC-to-Volt conversion:** Raw 16-bit unsigned ADC integers in the upstream OpenSignals `.txt` files were converted linearly to physical `Volts` (`units: V`) using the BioPlux hardware transfer specification: `((ADC / 65536) - 0.5) * 3.0 / 506.0` for the `7` bipolar EMG channels and `(ADC / 65536) * 3.0` for the `LED` synchronization channel, written to 24-bit BDF via MNE-BIDS with anonymised dates (`acq_time = n/a` in `*_scans.tsv`) and no digital filtering or resampling (`SoftwareFilters: n/a`).
- **Quality control:** `derivatives/neuralreport/` provides automated signal quality-control summaries.

## Licence and ethics status (2026-12-06)

- **Licence recorded for this deposit:** `CC-BY-NC-4.0` (Creative Commons Attribution-NonCommercial 4.0 International, matching `doi:10.4121/17021966.v3`; see `LICENSE`).
- **Ethics approvals recorded in `dataset_description.json`:** `"This research was conducted in accordance with the Declaration of Helsinki and the local ethics committee of the Technical University Delft approved the research protocol. Informed consent was obtained from all participants after being informed of the procedure of the study."` (verbatim from van Trigt et al., 2021, `https://doi.org/10.3389/fspor.2021.698592`).
