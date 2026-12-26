[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001789-blue)](https://doi.org/10.82901/nemar.nm001789)

# Avoiding sedentary behaviors requires more cortical resources than avoiding physical activity

This EEG derivative contains 290 event-related potential (ERP) averages from the manikin approach–avoidance task. Each of the 29 participants contributes ten condition averages. The files contain neither continuous raw EEG nor individual trials.

## Source

Cheval and colleagues released the data on [Zenodo, version 1](https://zenodo.org/records/1169140), DOI [10.5281/zenodo.1169140](https://doi.org/10.5281/zenodo.1169140), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The [study report](https://doi.org/10.1016/j.neuropsychologia.2018.07.029) describes the experiment and processing.

## Scope and participant grouping

All 290 EDF files in `ERP_by_subject_by_condition_data.zip` are represented in BrainVision format. The other 13 Zenodo files contain behavioral and self-report material, a workbook, analysis files, task software and stimuli. They are outside this EEG conversion. The paper reports that eight of 37 eligible volunteers were excluded after recording malfunctions, leaving the 29 people represented here.

Each distinct participant prefix in the EDF filenames defines one pseudonymous subject. We matched each exported waveform to its source by reproducing the BrainVision sample encoding and comparing SHA-256 digests. All 290 matches were unique. This corrects the earlier conversion that counted each condition as a separate person. Each subject's scans table lists the ten headers.

## Condition key

`task-manikin` denotes movement of a manikin toward or away from a stimulus. The `acq` label combines the source action and stimulus codes to distinguish condition averages within this task. Each row below contributes two files per person.

| Stimulus | Approach | Avoid |
| --- | --- | --- |
| Physical activity | AppAP | EvAP |
| Sedentary behavior | AppSED | EvSED |
| Neutral squares | AppCarre | EvCarre |
| Neutral circles | AppRond | EvRond |
| Neutral, shape unspecified | AppNeutre | EvNeutre |

The source distinguishes the Neutre averages from the two shape-specific averages. Their exact weighting is unspecified. No trial markers were reconstructed.

## Acquisition and timing

The study used a BioSemi ActiveTwo system at 1,024 Hz with 64 scalp channels and an earlobe reference electrode. The four additional eye electrodes described in the paper are absent from these exports. The authors report downsampling to 512 Hz, a 0.1–30 Hz passband, interpolation of noisy electrodes, ocular correction, artifact rejection, baseline correction and averaging by condition.

Each file stores 64 EEG channels in microvolts and 1,024 samples per channel at 512 Hz. The two seconds per file describe storage length. The paper describes an ERP analysis window from 200 ms before to 1,000 ms after stimulus onset. In 128 files all channels become constant before the final sample. We retained the entire export without inferring onset or trimming possible padding. Summing these lengths would not measure time spent recording participants.

## Ethics

The Participants section of the study report states, “The University of Geneva Ethics committee approved this research and informed consent process.”

## File organization

The root `participants.tsv` lists one row per person and `participants.json` defines the identifier. Each `sub-<label>/` directory contains a scans table and an `eeg/` directory. Under `eeg/`, open the BrainVision `.vhdr` header for the desired condition. Its `.eeg` companion holds the samples and the `.vmrk` file contains no trial markers. The matching EEG JSON sidecar describes acquisition and processing, and the channels TSV lists the 64 electrodes. The `derivatives/neuralreport/` directory contains the quality report and its summary.
