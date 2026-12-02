[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000684-blue)](https://doi.org/10.82901/nemar.nm000684)

# fNIRS hyperscanning: Finger and foot tapping dataset

fNIRS hyperscanning during imitation of finger and foot tapping in healthy adult dyads (Shadaydeh et al. 2025).

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1111%2Fejn.70252-blue)](https://doi.org/10.1111/ejn.70252)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

fNIRS dataset for "Directionality of Interpersonal Neural Influence in Functional Near-Infrared Spectroscopy Hyperscanning: Feasibility of Information-Theoretic Causality Analysis in Motor Tasks" Shadaydeh, M., Noering, V., Franz, M., Chand, T., Croy, I., &amp; Denzler, J. (2025). Directionality of [...]

## Source

- Repository: osf (osf:n4jqc)
- Dataset DOI: https://doi.org/10.17605/osf.io/n4jqc
- URL: https://osf.io/n4jqc
- Authors (from the source dataset description; the repository account list differs): Shadaydeh, Maha; Nöring, Vanessa; Franz, Marcel; Chand, Tara; Croy, Ilona; Denzler, Joachim
- Publication year: 2025
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1111/ejn.70252 (Directionality of Interpersonal Neural Influence in Functional Near‐Infrared Spectroscopy Hyperscanning: Feasibility of Information–Theoretic Causality Analysis in Motor Tasks) [dataset config (reviewed)]

## Contents of this copy

- Recordings converted: 19 of 19 selected (snirf files in the release); subjects: 19; total duration: 10.394 h.
- fNIRS recording files found by the census, by format: {'snirf': 19}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'': 2}. They stay available from the source repository.
- Tasks (BIDS task labels): MotorImitation.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type: channels.tsv type/units/status of 19 runs are those stated by the source BIDS channels.tsv (the SNIRF dataType is kept as exported by the authors).

## Participants

- participants.tsv lists the 19 converted subjects. Columns age, sex, hand, weight, height come from the source participants.tsv or the recording file headers (19 subjects).
- sub-NNa and sub-NNb are the two partners of dyad NN, recorded simultaneously (source README).
- The source participants.tsv gives no age, sex or handedness per subject (all n/a).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 at conversion and later set to 1 January of the recording year (see CHANGES; set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Measurement date: the SNIRF files of this copy carry MeasurementDate = 1 January of the recording year and MeasurementTime = the clock time of the recording start as released. The day and month of each recording are not in this copy; the SNIRF files inside sourcedata/osf_n4jqc/fNIRS_hyperscanning_dataset.zip were rewritten with the same MeasurementDate (CHANGES 1.0.12).
- Subject labels: the BIDS labels are the source participant codes of the release (01a, 01b, ...; partner a and b of each dyad), unchanged. The mapping from source codes to BIDS labels is included as sourcedata/subject_map.tsv (columns source_code and bids_label; every label equals its source code). It holds no names or other identifying information.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 19 of 19 converted files open with mne.io.read_raw_snirf (MNE-Python).

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (a) MNI / template 3D.

## Events

- 1252 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- For 19 runs the source BIDS events.tsv was copied as is (it is the curated event list).
- Trigger codes in trial_type (from the source README): 1 = start of task block; 4 = finger tapping, actor person A; 5 = foot tapping, actor A; 6 = finger tapping, actor person B; 7 = foot tapping, actor B; 8 = rest, actor A; 9 = rest, actor B; 11 = baseline, added programmatically by the authors 20 s after each trigger 8 or 9. The value column is an index assigned at BIDS export, not the trigger code. The SNIRF files of partner b carry no stimulus groups and trigger 11 is in no SNIRF file: those events come only from the authors' events.tsv.
- Condition labels found by the census: 11; 8; 9; 4; 5; 6; 7; 1.

## Known gaps

- The source README describes 10 dyads (20 participants), but the release contains 19 recordings: partner b of dyad 07 (sub-07b) is not included..
- The paper reports 11 dyads (22 participants); the source README describes 10 dyads for this release..

## Source data, code and quality checks (version 1.0.1)

- sourcedata/osf_n4jqc/: the original release files as downloaded, except for the de-identification edits listed in CHANGES (recording dates in the files and archives listed there set to 1 January of the recording year) (see sourcedata/README for origin, retrieval date, checksums, licence and the files left out by the privacy screen).
- code/: the conversion code and inputs used for this copy, run.sh to reproduce it from sourcedata/, review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK; channel layout CONSISTENT, 0 outlier recordings.
- sourcedata/paper/10.1111_ejn.70252.txt: plain text of the open-access paper (CC-BY; see sourcedata/paper/LICENSE.txt). The PDF is not included in this copy; the paper is cited by DOI.

## Paper and verification

- Paper: Maha Shadaydeh (first author) (2025). Directionality of Interpersonal Neural Influence in Functional Near‐Infrared Spectroscopy Hyperscanning: Feasibility of Information–Theoretic Causality Analysis in Motor Tasks. European Journal of Neuroscience. https://doi.org/10.1111/ejn.70252
- Association with this dataset: confirmed (data statement: OSF record: 'fNIRS dataset for' this article (full citation to Eur J Neurosci 62(6) e70252) / deposit ReferencesAndLinks https://doi.org/10.1760 [...]; N: 22 participants in 11 dyads recorded; 10 dyads with good data quality analysed / deposit 19 sub-* folders, one person per SNIRF (README: source describes 10 [...]; task: dyadic movement imitation (Model / Imitator; finger and foot tapping videos) / deposit TaskName MotorImitation (19); device: NIRx NIRSport2, 10.17 Hz, 8 emitters x 7 detectors per participant plus 8 short-distance channels / deposit NIRx, 10.1725 Hz, 8 sources, 15 detectors (7 [...]; authors: Shadaydeh M, Nöring V, Franz M, Chand T, Croy I, Denzler J (Eur J Neurosci 2025) / deposit Authors: the same six (OSF record creators)).
- Checked against this deposit at commit 4411c43816c9 (match in code/paper_match/match.json; every fact with deposit value, paper value, verdict, quote and source/page in code/paper_match/MATCH.md).
- Copy in this deposit: sourcedata/paper/10.1111_ejn.70252.txt (CC-BY; see sourcedata/paper/LICENSE.txt). The PDF is not included.
- Agrees (3): device.make (NIRx); device.sampling_rate_hz (10.17); placement.n_sources (8).
- Filled in from the paper (2): ManufacturersModelName = NIRSport2 in *_nirs.json (19 files) (doi:10.1111/ejn.70252, page 3, paragraph 7; note: one device per participant record); EthicsApprovals = approved by the ethics review board of the Faculty of Social and Behavioral Sciences of the University of Jena (FSV 22/0 [...] in dataset_description.json (doi:10.1111/ejn.70252, page 2, paragraph 5).
- Stated by the paper, not in the BIDS metadata of this deposit (documented in MATCH.md, not written into data or participant files) (8): device.short_separation (yes); device.n_short (8); placement.sd_distance_mm (30); placement.regions (left and right primary motor cortex (M1), left and right premotor cortex (PMC)); participants.age_mean (23.15); participants.age_sd (2.58); participants.age_unit (years); participants.population (adults).
- Disagrees (2): placement.n_detectors: deposit 15, paper 7; participants.n: deposit 19, paper 22. The data were kept; see Known issues.
- Ethics (paper): "approved by the ethics review board of the Faculty of Social and Behavioral Sciences of the University of Jena (FSV 22/063)" (doi:10.1111/ejn.70252, page 2, paragraph 5).

## Known issues

- Paper/report check, placement.n_detectors: the paper states 7 (doi:10.1111/ejn.70252, page 3, paragraph 7); the deposited data show 15 (match note: long-channel detectors per participant; the released files list 15 detectors (the 8 short-channel detectors counted separately)). The data were kept as released (raw data are the reference).
- Paper/report check, participants.n: the paper states 22 (doi:10.1111/ejn.70252, page 1 ; page 3, paragraph 0); the deposited data show 19 (match note: 22 recruited and recorded (11 dyads); 10 dyads (20 people) analysed; the release holds 19 people (README: partner b of dyad 07 not included)). The data were kept as released (raw data are the reference).
