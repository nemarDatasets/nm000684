VERDICT: FIX
# QA review: osf_n4jqc (converter 4efc8a880f, no dataset config)

## Summary
This is an fNIRS hyperscanning release (NIRx NIRSport 2, 10.17 Hz, 760/850 nm). The source is a zipped MNE-BIDS tree with 19 SNIRF files:
dyads 01-10 with partners a/b, and 07b absent. The SNIRF copies are exact (19/19). The curated source events.tsv files were copied (BOM
stripped). For every "a" run, all 44 non-baseline events lie on a SNIRF stim onset. Dates are reduced to day 01 and privacy is clean.
Two P1 metadata defects remain, both fixable by config: dataset_description Authors are MNE-BIDS placeholders, and the numeric trigger
codes in trial_type are not explained anywhere in the copy, although the source README defines them. There are also P2 follow-ups (dyad
structure / missing 07b, event evidence for the "b" runs, the gate).

## Findings

### P1-1 dataset_description Authors are placeholders `[Unspecified1]`, `[Unspecified2]`
- Evidence: source BIDS/dataset_description.json (MNE-BIDS default) has Name "[Unspecified]" and those Authors. dataset_text.py:97-98 lets
  any non-empty source Authors list override the repository creators. The Name was handled through GENERIC_TITLE (dataset_text.py:90);
  the Authors were not.
- The real authors are in the README Creators line (DataCite) and in the source README citation (Shadaydeh, Nöring, Franz, Chand, Croy, Denzler, 2025).
- Fix (config): `authors` as in PROPOSED_CONFIG (citation order of the source README).
- Fix (code, NEEDS_CODE): ignore source Authors that match `^\[Unspecified\d*\]$`. Also note that dataset_text.py:259-260 then labels
  cfg authors "from the source dataset description; the repository account list differs", which would be untrue here.

### P1-2 Trigger-code meanings are missing, so the events cannot be interpreted
- Evidence: trial_type holds codes 1, 4, 5, 6, 7, 8, 9, 11 (for example, sub-01a: 1 x2, 4/5/6/7 x5, 8/9 x11, 11 x22).
  task-MotorImitation_events.json has no Levels, and the README only lists "Condition labels found by the census: 11; 8; 9; ...".
- The source README defines the codes: 1 start of task block; 4 finger tapping (actor A); 5 foot tapping (actor A); 6 finger tapping (actor B);
  7 foot tapping (actor B); 8 rest (actor A); 9 rest (actor B); 11 baseline, added programmatically 20 s after trigger 8 or 9.
- The `value` column is not the trigger code. It is an MNE-BIDS running index (for example, trial_type 8 has value 7), so users can easily
  read it wrongly.
- Fix (config): `events_note` with the table (PROPOSED_CONFIG).
- Fix (NEEDS_CODE): dataset_text.py:423-424 prints events_note only when the release has no events (`ne == 0`), so this note is silently
  dropped today. Print it whenever it is set. Ideally, also allow a config `trial_type_levels` that is written as Levels into
  task-*_events.json.

### P2-3 Dyad structure and the missing participant are not stated
- "sub-NNa"/"sub-NNb" are the two partners of dyad NN (source README: "'Sub' refers to a dyad, with 'a' or 'b' indicating the imitation partner").
- The source README says 10 dyads (20 participants), but the release holds 19 recordings. sub-07b is absent from the zip (census measured
  19 as well). The README quotes the paper's 11 dyads / 22 participants without saying that this release has fewer.
- participants.tsv is all n/a, as in the source. That is correct, but the README should say that no demographics are released per subject.
- Fix (config): `participants_note` and `known_gaps` (PROPOSED_CONFIG).

### P2-4 Event evidence is weaker than the README claims (gate, NEEDS_CODE)
- The 9 "b" SNIRFs contain no stim groups (events_src 0). Their 65-66 events come only from the authors' events.tsv. The 22 trigger-11
  rows per run are not in any SNIRF (they were added programmatically). The README says the conversion was checked "by counting events
  independently in the source", which is not true for these rows: gate events expected = tsv = len(source events.tsv) (convert.py:576-578).
  So 1252 = 1252 is a comparison of a file with itself; src_stim_rows is 439.
- I checked independently: on the "a" runs, 0 of 43-44 non-11 events miss a SNIRF stim onset (tolerance 1 sample). On every run,
  |onset - sample/fs| < 1 sample. The b timelines are their own (sub-01b events are about 1 s later than 01a, matching its own recording).
- Fix (README via config): add the facts to `events_note` (PROPOSED_CONFIG). Fix (code): gate `events_tsv_onsets_in_stim` and report runs
  without SNIRF stim separately, instead of counting them as independently verified.

### P3-5 Minor
- coordsystem "Other"/mm is correct (the source states no frame). The census class "(a) MNI / template 3D" is an inference, and the README
  prints it next to the "Other" statement. A short note that the census class is inferred would avoid confusion.
- The README "Original description" is the truncated DataCite text. The source README (study description, NIRSport 2) is richer. Its
  contact e-mail was correctly not copied.

## Checks performed
- Packet, gate_report, conversion summary, privacy.json (0), subject_map (identity 01a..10b, 19 labels).
- Source: /voyager/ceph/groups/sdp190/bpinto/fnirs500-20261103/data/osf/n4jqc. I read the README, the zip member list (118 files;
  no 07b) and the inner dataset_description, participants.tsv/json, events.json, nirs.json and sub-01a/01b events.tsv (BOM in the source header).
- h5py on all 19 outputs: time[0] = 0; MeasurementDate YYYY-MM-01; MeasurementTime (time of day) kept, which is allowed;
  ManufacturerName NIRx; LengthUnit mm; probe with 2D/3D positions and landmarks. Stim groups were tallied per run against events.tsv (see P2-4).
- Output events.tsv header has no BOM. Validator: 0 errors; TSV_ADDITIONAL_COLUMNS_UNDEFINED is the `sample` column (19 warnings).
- Paper DOI 10.1111/ejn.70252 is a confirmed census link. Licence CC-BY-4.0 (DataCite and source README). Subjects 19 = census 19.

## Not covered
- Signal-level checks beyond the converter's compare(). Paper values (the 21 F / 1 M sex split and the ages) cannot be mapped per subject.
- NEMAR/OpenNeuro duplicate check (no network).

## PROPOSED_CONFIG
```json
{
  "formats": ["snirf"],
  "subjects_expected": 19,
  "subjects_evidence": "zip BIDS/ holds 19 sub-*/nirs/*_nirs.snirf (dyads 01-10, partners a/b; sub-07b absent); census measured 19",
  "authors": ["Shadaydeh, Maha", "Nöring, Vanessa", "Franz, Marcel", "Chand, Tara", "Croy, Ilona", "Denzler, Joachim"],
  "license": "CC-BY-4.0",
  "paper_doi": "10.1111/ejn.70252",
  "events_note": "Trigger codes in trial_type (from the source README): 1 = start of task block; 4 = finger tapping, actor person A; 5 = foot tapping, actor A; 6 = finger tapping, actor person B; 7 = foot tapping, actor B; 8 = rest, actor A; 9 = rest, actor B; 11 = baseline, added programmatically by the authors 20 s after each trigger 8 or 9. The value column is an index assigned at BIDS export, not the trigger code. The SNIRF files of partner b carry no stimulus groups and trigger 11 is in no SNIRF file: those events come only from the authors' events.tsv.",
  "participants_note": [
    "sub-NNa and sub-NNb are the two partners of dyad NN, recorded simultaneously (source README).",
    "The source participants.tsv gives no age, sex or handedness per subject (all n/a)."
  ],
  "known_gaps": [
    "The source README describes 10 dyads (20 participants), but the release contains 19 recordings: partner b of dyad 07 (sub-07b) is not included.",
    "The paper reports 11 dyads (22 participants); the source README describes 10 dyads for this release."
  ]
}
```

## NEEDS_CODE
- dataset_text.py:97-98: skip MNE-BIDS placeholder Authors (`[Unspecified*]`) and fall back to the repository creators. Fix the
  README wording at dataset_text.py:259-260 when cfg authors are used.
- dataset_text.py:423-424: print `events_note` whenever it is set, not only when there are no events. Optional `trial_type_levels`
  config written as Levels into task-*_events.json.
- gate.py / convert.py:568-578: gate the source events.tsv onsets against the SNIRF stim. Do not count runs without SNIRF stim as
  independently verified in the README.
