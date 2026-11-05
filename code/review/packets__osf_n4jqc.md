# Review packet: osf_n4jqc

- cid: osf:n4jqc | family: snirf | census format: snirf | device: NIRx | licence: CC-BY-4.0 | census hours 10.39 | census participants 19
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/osf_n4jqc/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids (commit f39c2bb7ec)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids/configs/osf_n4jqc.json

## Gate report
```json
{
 "id": "osf_n4jqc",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 571,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 380,
   "warning:JSON_KEY_RECOMMENDED": 172,
   "warning:TSV_ADDITIONAL_COLUMNS_UNDEFINED": 19
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 19,
  "ok": 19,
  "data_exact": 19,
  "n_times_ok": 19,
  "time_equal": 19,
  "mne_ok": 19
 },
 "events": {
  "expected": 1252,
  "tsv": 1252,
  "src_stim_rows": 439,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 19
 },
 "warnings": [],
 "privacy": {
  "n_files": 120,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 120,
 "bytes": 73855799,
 "subjects": 19,
 "hours": 10.394,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 19, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 19; ok 19; fail 0; subjects 19 (census measured 19); hours 10.394; subject rules {'bids': 19}
- errors: 0
- first and last recordings (of 19):
  - {"bids": "sub-01a/nirs/sub-01a_task-MotorImitation_nirs.snirf", "n_times_src": 20366, "n_times_out": 20366, "n_ch_src": 56, "data_exact": true, "time_equal": true, "events_src": 44, "events_tsv": 66, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 2002.06, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 56}}
  - {"bids": "sub-01b/nirs/sub-01b_task-MotorImitation_nirs.snirf", "n_times_src": 20368, "n_times_out": 20368, "n_ch_src": 56, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 66, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 2002.26, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 56}}
  - {"bids": "sub-02a/nirs/sub-02a_task-MotorImitation_nirs.snirf", "n_times_src": 20031, "n_times_out": 20031, "n_ch_src": 56, "data_exact": true, "time_equal": true, "events_src": 44, "events_tsv": 66, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 1969.13, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 56}}
  - {"bids": "sub-10a/nirs/sub-10a_task-MotorImitation_nirs.snirf", "n_times_src": 20903, "n_times_out": 20903, "n_ch_src": 56, "data_exact": true, "time_equal": true, "events_src": 44, "events_tsv": 66, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 2054.85, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 56}}
  - {"bids": "sub-10b/nirs/sub-10b_task-MotorImitation_nirs.snirf", "n_times_src": 20902, "n_times_out": 20902, "n_ch_src": 56, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 66, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 2054.75, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 56}}
- aggregates over recordings: {'data_exact': 19, 'time_equal': 19, 'mne_ok': 19, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 19, 'events_from_source_events_tsv': 19}

## Tree (top level + first subject; tree total 120 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01a
- sub-01b
- sub-02a
- sub-02b
- sub-03a
- sub-03b
- sub-04a
- sub-04b
- sub-05a
- sub-05b
- sub-06a
- sub-06b
- sub-07a
- sub-08a
- sub-08b
- sub-09a
- sub-09b
- sub-10a
- sub-10b
- task-MotorImitation_events.json

## dataset_description.json
```
{
  "Name": "fNIRS hyperscanning: Finger and foot tapping dataset",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Shadaydeh, Maha",
    "Nöring, Vanessa",
    "Franz, Marcel",
    "Chand, Tara",
    "Croy, Ilona",
    "Denzler, Joachim"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17605/osf.io/n4jqc",
    "https://osf.io/n4jqc",
    "https://doi.org/10.1111/ejn.70252"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "f39c2bb7ec",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17605/osf.io/n4jqc",
      "URL": "https://osf.io/n4jqc"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1111/ejn.70252)."
}

```
## participants.tsv
```
participant_id	age	sex	hand	weight	height
sub-01a	n/a	n/a	n/a	n/a	n/a
sub-01b	n/a	n/a	n/a	n/a	n/a
sub-02a	n/a	n/a	n/a	n/a	n/a
sub-02b	n/a	n/a	n/a	n/a	n/a
sub-03a	n/a	n/a	n/a	n/a	n/a
sub-03b	n/a	n/a	n/a	n/a	n/a
sub-04a	n/a	n/a	n/a	n/a	n/a
sub-04b	n/a	n/a	n/a	n/a	n/a
sub-05a	n/a	n/a	n/a	n/a	n/a
sub-05b	n/a	n/a	n/a	n/a	n/a
sub-06a	n/a	n/a	n/a	n/a	n/a
sub-06b	n/a	n/a	n/a	n/a	n/a
sub-07a	n/a	n/a	n/a	n/a	n/a
sub-08a	n/a	n/a	n/a	n/a	n/a
sub-08b	n/a	n/a	n/a	n/a	n/a
sub-09a	n/a	n/a	n/a	n/a	n/a
sub-09b	n/a	n/a	n/a	n/a	n/a
sub-10a	n/a	n/a	n/a	n/a	n/a
sub-10b	n/a	n/a	n/a	n/a	n/a

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "age": {
    "Description": "Age as given in the source (participants.tsv, or the recording file header)",
    "Units": "year"
  },
  "sex": {
    "Description": "Sex as given in the source"
  },
  "hand": {
    "Description": "hand as given in the source per-subject table or folder layout"
  },
  "weight": {
    "Description": "weight as given in the source per-subject table or folder layout"
  },
  "height": {
    "Description": "height as given in the source per-subject table or folder layout"
  }
}

```
## README
```
# fNIRS hyperscanning: Finger and foot tapping dataset

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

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

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 19 of 19 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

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


```
## sample sub-01a/nirs/sub-01a_task-MotorImitation_nirs.json
```
{
  "TaskName": "MotorImitation",
  "SamplingFrequency": 10.1725,
  "NIRSChannelCount": 56,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 15,
  "RecordingDuration": 2002.06,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH",
  "PowerLineFrequency": 50.0,
  "SoftwareFilters": "n/a",
  "EEGChannelCount": 0,
  "EOGChannelCount": 0,
  "ECGChannelCount": 0,
  "EMGChannelCount": 0,
  "MiscChannelCount": 0,
  "TriggerChannelCount": 0
}

```
## sample sub-01a/nirs/sub-01a_task-MotorImitation_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status	status_description
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	V	good	n/a
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	V	good	n/a
S1_D8 760	NIRSCWAMPLITUDE	S1	D8	760.0	V	good	n/a
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	V	good	n/a
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	V	good	n/a
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	V	good	n/a
S2_D9 760	NIRSCWAMPLITUDE	S2	D9	760.0	V	good	n/a
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.0	V	good	n/a
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	V	good	n/a
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	V	good	n/a
S3_D10 760	NIRSCWAMPLITUDE	S3	D10	760.0	V	good	n/a
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	V	good	n/a
S4_D5 760	NIRSCWAMPLITUDE	S4	D5	760.0	V	good	n/a
S4_D11 760	NIRSCWAMPLITUDE	S4	D11	760.0	V	good	n/a
S5_D3 760	NIRSCWAMPLITUDE	S5	D3	760.0	V	good	n/a
S5_D4 760	NIRSCWAMPLITUDE	S5	D4	760.0	V	good	n/a
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	V	good	n/a
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	V	good	n/a
S5_D12 760	NIRSCWAMPLITUDE	S5	D12	760.0	V	good	n/a
S6_D6 760	NIRSCWAMPLITUDE	S6	D6	760.0	V	good	n/a
S6_D7 760	NIRSCWAMPLITUDE	S6	D7	760.0	V	good	n/a
S6_D13 760	NIRSCWAMPLITUDE	S6	D13	760.0	V	good	n/a
S7_D4 760	NIRSCWAMPLITUDE	S7	D4	760.0	V	good	n/a
S7_D6 760	NIRSCWAMPLITUDE	S7	D6	760.0	V	good	n/a
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	V	good	n/a
S7_D14 760	NIRSCWAMPLITUDE	S7	D14	760.0	V	good	n/a
S8_D7 760	NIRSCWAMPLITUDE	S8	D7	760.0	V	good	n/a
S8_D15 760	NIRSCWAMPLITUDE	S8	D15	760.0	V	good	n/a
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	V
```
## sample sub-01a/nirs/sub-01a_task-MotorImitation_events.tsv
```
onset	duration	trial_type	value	sample
50.72279999999999	10.0	1	1	516
63.894999999999996	10.0	8	7	650
83.84989999999999	0.0	11	2	853
124.25119999999998	10.0	4	3	1264
144.3044	10.0	8	7	1468
164.2593	0.0	11	2	1671
204.36569999999998	10.0	5	4	2079
224.32059999999998	10.0	8	7	2282
244.27549999999997	0.0	11	2	2485
284.3819	10.0	4	3	2893
304.4351	10.0	8	7	3097
324.39	0.0	11	2	3300
364.4964	10.0	5	4	3708
384.54959999999994	10.0	8	7	3912
404.50449999999995	0.0	11	2	4115
444.61089999999996	10.0	5	4	4523
464.66409999999996	10.0	8	7	4727
484.61899999999997	0.0	11	2	4930
524.7253999999999	10.0	4	3	5338
544.7786	10.0	8	7	5542
564.7334999999999	0.0	11	2	5745
604.7416	10.0	4	3	6152
624.7947999999999	10.0	8	7	6356
644.7497	0.0	11	2	6559
684.8561	10.0	5	4	6967
704.9092999999999	10.0	8	7	7171
724.8642	0.0	11	2	7374
764.9706	10.0	5	4	7782
785.0237999999999	10.0	8	7	7986
804.9786999999999	0.0	11	2	8189
845.0850999999999	10.0	4	3	8597
865.1383	10.0	8	7	8801
885.0931999999999	0.0	11	2	9004
925.1012999999999	10.0	1	1	9411
1131.9244999999999	10.0	9	8	11515
1151.8793999999998	0.0	11	2	11718
1191.9858	10.0	7	6	12126
1212.039	10.0	9	8	12330
1231.9939	0.0	11	2	12533
1272.1002999999998	10.0	6	5	12941
1292.1535	10.0	9	8	13145
1312.1083999999998	0.0	11	2	13348
1352.1164999999999	10.0	7	6	13755
1372.1697	10.0	9	8	13959
1392.1245999999999	0.0	11	2	14162
1432.2309999999998	10.0	6	5	14570
1452.2841999999998	10.0	9	8	14774
1472.2390999999998	0.0	11	2	14977
1512.3455	10.0	6	5	15385
1532.3987	10.0	9	8	15589
1552.
```
## sample sub-01a/nirs/sub-01a_optodes.tsv
```
name	type	x	y	z
S1	source	-77.435	19.001	18.879
S2	source	-35.971	27.644	77.821
S3	source	-70.634	-11.463	63.077
S4	source	-39.429	-48.345	92.764
S5	source	-0.461	-8.416	101.365
S6	source	69.701	-9.782	63.617
S7	source	35.174	28.261	77.967
S8	source	76.997	20.379	19.465
D1	detector	-63.1	23.879	52.682
D2	detector	-84.098	-13.846	24.756
D3	detector	-39.835	-9.543	89.911
D4	detector	-0.371	29.335	87.712
D5	detector	-0.485	-48.239	102.848
D6	detector	38.717	-8.599	90.282
D7	detector	62.315	24.986	53.08
D8	detector	-75.2966	25.9292	18.8678
D9	detector	-30.0378	33.1012	78.1636
D10	detector	-67.8312	-4.32872	63.4809
D11	detector	-42.0048	-40.2485	92.3202
D12	detector	7.1855	-8.92271	101.052
D13	detector	72.3098	-17.856	63.2851
D14	detector	39.6773	22.3044	78.0889
D15	detector	79.0486	13.0443	19.8343

```
## sample sub-01a/nirs/sub-01a_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
