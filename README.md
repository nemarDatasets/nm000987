[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000987-blue)](https://doi.org/10.82901/nemar.nm000987)

# fNIRS dataset for the analysis of oxygen saturation in the primary motor cortex during a single hand movement.
Functional near-infrared spectroscopy (fNIRS) trials recorded over the primary motor cortex while participants moved the left or
the right hand, released by S.A. Kurkin, Artem Badarin, V.A. Maximenko, Vadim V. Grubov and Alexander E. Hramov on figshare
(https://doi.org/10.6084/m9.figshare.13530863, CC BY 4.0). This is a BIDS copy of the fNIRS part of that release. The dataset name is the title of the source record.
## What the source contains, and what is here
The source is one MATLAB file, `data.mat`. Its fNIRS part (`subject_O2sat`) holds, for 9 subjects, baseline-corrected oxygen
saturation for single trials: arrays of 145 samples x 20 trials x 23 channels per hand (one subject has 21 trials per hand), with a
time vector from 0 to 18.43 s (sample interval 0.128 s, i.e. the 7.8125 Hz sampling rate the record states). The source does not
hold continuous recordings or raw light intensities. For that reason the dataset is typed as a BIDS derivative
(`DatasetType: derivative`); `GeneratedBy` in `dataset_description.json` quotes the record's description of the processing.
- Each run is ONE trial, written unchanged with the source time vector, `RecordingType` "epoched". `task-righthand` and
  `task-lefthand` hold the right-hand and left-hand trials; `run-KK` is the position of the trial in the source array for that hand.
- The signal is the relative change of oxygen saturation, (SaO2 - SaO2base)/SaO2base (source record), a dimensionless quantity.
  It is not oxy- or deoxyhaemoglobin concentration, and the source does not hold those. BIDS and MNE-Python have no channel type
  for it: the channels are typed MISC, and `mne.io.read_raw_snirf` (MNE 1.13) does not open these files. The SNIRF files are valid
  and can be read with h5py or pysnirf2.
- The record describes sixteen volunteers; `data.mat` holds 9 subjects. Which of the volunteers they are is not stated.
  `sub-01` ... `sub-09` follow the order of the source array.
- The record says the trials "were time-locked to the command". Which point of the trial (attention cue, arrow, or movement
  phase) corresponds to time 0 of the stored segment is not stated, so `events.tsv` marks only the whole segment and the hand.
## Experiment (from the source record)
Each hand movement trial: fixation cross for 2 s, then an arrow indicating the hand for 1.5 s, then 5 s of motor execution
("bending and unbending of fingers to the palm's center"), then 15 s of rest. 40 trials (20 per hand) in random order.
Device: NIRScout (NIRx, Germany), 8 sources and 8 detectors, sampling rate 7.8125 Hz, optodes over the primary motor cortex on an
EASYCAP cap, 23 channels.
## What the source does not state
- Wavelengths, optode coordinates and which source and detector form each channel (the montage is shown only as a figure,
  `Fig1.png`, at the source). Channel k is written as the nominal pair S<k>_D<k>; coordinates are n/a (NaN in the SNIRF arrays);
  the SNIRF wavelength array holds [0, 0], meaning "not stated".
- Age and sex per subject (the record gives only the group: males, 20 to 45 years).
## Not converted
The EMG envelopes in `data.mat` (`subject_EMG`) and the montage figure remain at the source record.
## Ethics approval
> The experimental procedure was performed following the Helsinki’s Declaration and approved by the local Ethics Committee of the Innopolis University.
(Quoted from the description of the source record, https://doi.org/10.6084/m9.figshare.13530863.)
## License and citation
CC-BY-4.0. Please cite the source dataset (https://doi.org/10.6084/m9.figshare.13530863). A paper with the same title and authors is
https://doi.org/10.1140/epjp/s13360-021-01516-7 (the record itself does not link it).

## Conversion

Each trial in `data.mat` (`subject_O2sat`) was written without altering values or the source time vector into an epoched SNIRF run (`task-lefthand` / `task-righthand`, `run-01`..`run-21`), with `DatasetType: derivative` documenting the upstream band-pass filtering (0.01–0.1 Hz) and baseline correction. Signal values are unchanged from the source MATLAB arrays.

## SNIRF data type label (version 1.0.2)
- The SNIRF files label the signal with the SNIRF specification label StO2 (tissue oxygen saturation); earlier files used the non-standard label O2sat. The values are the source's relative change of oxygen saturation, (SaO2 - SaO2base)/SaO2base, a dimensionless quantity, not absolute saturation. Channel names in channels.tsv end in StO2.

## Citation and contact

S.A. Kurkin, Artem Badarin, V.A. Maximenko, Vadim V. Grubov, Alexander E. Hramov. "fNIRS dataset for the analysis of oxygen saturation in the primary motor cortex during a single hand movement.". https://figshare.com/articles/dataset/13530863. This deposit is a signal-identical BIDS conversion of that release.

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matches the source figshare record https://doi.org/10.6084/m9.figshare.13530863, released under Creative Commons Attribution 4.0 International).
- Ethics approvals recorded in dataset_description.json: The experimental procedure was performed following the Helsinki’s Declaration and approved by the local Ethics Committee of the Innopolis University. (https://doi.org/10.6084/m9.figshare.13530863).

## At a glance

- 9 participant(s); 362 SNIRF recording(s); task(s): lefthand, righthand; device (sidecar): NIRx NIRScout; 23 channels per recording; sampling 7.8125 Hz (7.81 Hz rounded; conversion is signal-identical; details in Conversion above).

## File organization

- `dataset_description.json`, `CHANGES`, `README`, `participants.tsv`: BIDS root metadata and participant table (9 subjects, `sub-01` through `sub-09`).
- `sub-XX/nirs/`: Per-subject epoched fNIRS trial recordings (362 `.snirf` files total across `task-lefthand` and `task-righthand`), each accompanied by `_nirs.json`, `_channels.tsv`, `_events.tsv`, and `_events.json`, plus per-subject `_optodes.tsv` and `_coordsystem.json`.
