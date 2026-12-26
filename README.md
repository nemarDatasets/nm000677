# Time-normalization approach for fNIRS data during tasks with high variability in duration

This BIDS-NIRS conversion contains raw functional near-infrared spectroscopy (fNIRS) recordings of 8 children aged 8 to 10 years, 4 with developmental coordination disorder (DCD) and 4 typically developing, during three motor and balance tasks. It has 24 recordings, one per child and task, 1.257 hours in total.

## Source

- Record: Time-normalization approach for fNIRS data during tasks with high variability in duration, by Falivene, Johnson, Klingels, Meyns, Verbecque, Hallemans, Biffi, Piazza and Crippa (2025)
- URL: https://zenodo.org/records/10124956
- DOI: https://doi.org/10.5281/zenodo.10124956
- Paper: Time-Normalization Approach for fNIRS Data During Tasks with High Variability in Duration, Sensors 2025, https://doi.org/10.3390/s25061768
- Licence: CC BY-NC 4.0 (CC-BY-NC-4.0), as stated by the Zenodo record

Please cite the record and the paper.

## Contents

- sub-01 to sub-08: 24 SNIRF recordings with their channels.tsv, events.tsv and JSON sidecars, and optode positions per participant.
- derivatives/fnirs-montage/: optode and channel positions mapped to fsaverage space (heuristic; see its README).
- derivatives/neuralreport/: an automatic quality report.
- code/: the conversion scripts and the records of the checks made during conversion. They are kept as documentation. The scripts reflect the original conversion. Running them requires the Zenodo archive and configuration files omitted from this release.

Not included: the original Zenodo archive (one ZIP file), any table linking participants here to the source codes, and the text or PDF of the paper. All 24 SNIRF recordings from Zenodo record 10124956 were converted. Earlier Git revisions contain the source archive and subject map.

## Participants

Labels are neutral and were assigned in an order unrelated to the source codes. The group (DCD or typically developing), age and sex of individual children are not given here.

## Tasks and events

| task label | task in the source record | events |
| --- | --- | --- |
| Alternatestairtouching | tapping a stool alternately with the left and right foot, as fast and controlled as possible | steps (40) |
| Leaning | leaning sideways as far as possible while seated | LeanL (35), LeanR (45) |
| Walking | walking 6 metres over level ground | BWA (48) |

There are 168 events. trial_type is the stimulus name stored in the source file, and durations differ because the tasks are self-paced. In one Leaning recording the source file labels all 10 events LeanR, while the other seven have 5 LeanL and 5 LeanR; this was kept as released. In that recording, both stimulus groups have the same name.

## Recordings

- NIRx NIRSport2, raw continuous-wave intensity at 760 and 850 nm, sampled at 10.1725 Hz (10.17 Hz when rounded). The paper gives the rate as 10.27 Hz; the value here is the one in the files.
- 60 channels per recording: 30 source-detector pairs at two wavelengths, from 8 sources and 15 detectors. The paper states 8 dual-tip detectors; the files list 15 detector positions.
- Optode positions are those stored in the source files. Their coordinate frame is not stated.

## Conversion

The conversion retains the optical intensity samples, relative time vectors, probe geometry and stimuli. It also retains three accelerometer axes and three gyroscope axes in each SNIRF file. No filtering, resampling or time normalization was applied during conversion.

The SNIRF files were rebuilt with neutral metadata. SubjectID contains the numeric part of the BIDS label. MeasurementDate and MeasurementTime are fixed placeholders (1985-01-01 and 00:00:00) in every file. The remaining metadata tags describe units and, in 15 files, the manufacturer. The paper identifies the NIRx NIRSport2 as the instrument for the study, so all 24 recording sidecars specify the manufacturer and model.

## Ethics

The paper states: "This study was conducted in accordance with the Declaration of Helsinki and approved by the Committee for Medical Ethics UZA-UAntwerp (B300201941833)." It also states: "Parents, on behalf of their children, signed official informed consent to participate in the study."
