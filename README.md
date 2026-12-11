[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001201-blue)](https://doi.org/10.82901/nemar.nm001201)

# Supporting data for: "Steady state visual evoked potentials in reading aloud: Effects of lexicality, frequency and orthographic familiarity"

## What this dataset is

BIDS (raw) EEG dataset: Supporting data for: "Steady state visual evoked potentials in reading aloud: Effects of lexicality, frequency and orthographic familiarity". This deposit contains 16 participant(s); 16 EEG recording(s); task(s): ssvep. Source record: https://zenodo.org/records/2577156.
Supporting data for the article "Steady state visual evoked potentials in reading aloud: Effects of lexicality, frequency and orthographic familiarity". The dataset consists of the 16 original .bdf files.

This BIDS dataset contains 16 recordings (16 BDF) from 16 subject labels, 7.6 h of data in total (measured from the file headers).


## Citation and contact

Montani Veronica. "Supporting data for: "Steady state visual evoked potentials in reading aloud: Effects of lexicality, frequency and orthographic familiarity"". https://zenodo.org/records/2577156. This deposit packages that release into BIDS format.

## Source
Upstream record: Supporting data for: "Steady state visual evoked potentials in reading aloud: Effects of lexicality, frequency and orthographic familiarity", https://doi.org/10.5281/zenodo.2577156 (version 1, CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1016/j.bandl.2019.01.004
Participant count: the upstream record's description states no participant count (its other files or its paper may); the 16 subject labels come from the upstream file and folder names, and no mapping of labels to participants was added or inferred.

## What was converted
- Every EEG/physiological recording in BDF format found in the upstream record, one BIDS recording per upstream file. Subject (and, where present, session and run) labels come from the upstream file and folder names; the task label is explained below.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.
- The file names carry no task name; the task label `ssvep` was taken from the upstream record text (the upstream record title names the paradigm 'Steady state visual' ("...Supporting data for: "Steady state visual evoked potentials in reading aloud: Effects of le..."); no file or folder name carries a task name).

## What was left out
Everything that is not a raw recording is not part of this deposit. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 512.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json (from Montani et al., Brain and Language 2019, doi:10.1016/j.bandl.2019.01.004): Approved by the local ethics committee of the University of Aix-Marseille, conducted in accordance with the Declaration of Helsinki.

## At a glance

- 16 participant(s); 16 EEG recording(s); task(s): ssvep; device (sidecar): Biosemi; sampling 512.0 Hz (raw recordings packaged into BIDS; details in Conversion above).

## Ethics

From Montani et al. (2019, Brain and Language, doi:10.1016/j.bandl.2019.01.004): The procedure was approved by the local ethics committee of the University of Aix-Marseille, and the experiment was performed in accordance with relevant guidelines and regulations and with the Declaration of Helsinki.
