[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001324-blue)](https://doi.org/10.82901/nemar.nm001324)

# Post-hypnotic Suggestions of Safety and Neuronal Signals of Reward Sensitivity

## What this dataset is

**Scope of this NEMAR copy (raw EEG only):** the title above is the published title of the Zenodo source record (https://doi.org/10.5281/zenodo.5233656, version 1, published 2021-08-22, CC-BY-4.0). This NEMAR copy contains only the 24 raw continuous BrainVision EEG recordings (`H01` to `H24`, 27.69 h, `task-riskgamesafety`, covering the hypnosis procedure, the monetary risk game in post-hypnotic safety and control conditions, and the delay game). The source record's supplementary files — behavioural and questionnaire CSV tables, ERP mean-amplitude and trial-list text files, trigger description text file, R and MATLAB analysis scripts, and TIFF figures — are not included here and remain available in the Zenodo release.

Raw EEG (BrainVision, 500 Hz) from 24 highly suggestible adults. Each participant was hypnotized and given a post-hypnotic suggestion of safety, then played a risk game with monetary rewards in two conditions in balanced order: once using the post-hypnotic safety trigger and once using a control trigger. There is one continuous recording per participant covering the whole session (`task-riskgamesafety`): according to the markers and the record's trigger list, each recording also contains the hypnosis procedure and a delay game played in a control and a hypnosis condition, which the publication does not report. EEG only: the record's behavioural, questionnaire and analysis files are not included. The recordings are raw: no filtering, re-referencing, resampling or epoching was applied.

## Source

- Source title: Post-hypnotic Suggestions of Safety and Neuronal Signals of Reward Sensitivity
- Source record: Schmidt, Barbara (2021). Zenodo, https://doi.org/10.5281/zenodo.5233656 (published 2021-08-22; the record's only version).
- Licence of the source record: Creative Commons Attribution 4.0 International. This dataset is distributed under the same licence (`CC-BY-4.0`).
- Publication: Böhmer, J., & Schmidt, B. (2022). Safety on demand: Post-hypnotic suggestions of safety reduce neural signals of reward sensitivity with long-term beneficial effects. Psychophysiology, 59(7), e14015. https://doi.org/10.1111/psyp.14015 . The record's description names this article, and the article's data availability statement cites https://doi.org/10.5281/zenodo.5233656 .

## What was converted and what was left out

The source record holds 108 files.
- Converted: the 24 BrainVision recordings (`H01` to `H24`, header, marker and data file each; 72 files), one BIDS recording per participant.
- Left out: 18 `.txt` files (the record's `Readme.txt`, its EEG trigger list `Studie204_EEG_Trigger_Description.txt`, 12 tables of ERP mean amplitudes and 4 trial lists), 4 `.csv` behavioural and questionnaire tables, 4 `.R` and 5 MATLAB `.m` analysis scripts, and 5 `.tif` figures. They remain available in the source record.
- The BrainVision signal data were not modified. Files were renamed to BIDS names and the references between header, marker and data file updated accordingly. In the 24 marker files the date and time of the `New Segment` marker was replaced by `19000101000000000000`; all other marker positions, types and descriptions are unchanged.

## Participants and recordings

- Participants: 24. The record and the publication both state that 24 highly suggestible participants were tested. The subject labels (`sub-H01` to `sub-H24`) are the source file names. `participants.tsv` lists the labels only; no demographic or questionnaire data were added.
- Recordings: 24 continuous recordings, one per participant, 27.69 h in total, measured from the file headers (62 to 79 minutes each).
- Task label `riskgamesafety`: the task reported in the publication (risk game in the safety and control conditions). The label covers the whole recorded session, which also includes the hypnosis procedure and the delay game; conditions and tasks are not split into separate files.
- Events: `events.tsv` lists the BrainVision markers of each recording (`Stimulus/S<code>`). The record's trigger list (not included here) defines them, among others: 64-68 hypnosis introduction, hypnosis test, safety suggestion, hypnosis reinstatement, hypnosis end; 130/131 start/end of the control-condition risk game; 135/136 start/end of the safety-condition risk game; 140/141 and 145/146 start/end of the control- and hypnosis-condition delay game; 161-164 response buttons; 169-174 and 189-194 risk options shown left or right; 209-214 risk option chosen; 229 card choice; 230/231 positive/negative feedback; 232-234 ratings; 237-247 delay game events. In the converted files the end marker of the safety-condition risk game (136) does not occur.

## Channels

Each recording has 64 channels at 500 Hz: 62 scalp EEG channels (extended 10-20 positions) and two channels labelled `EOG` and `ECG` (typed `EOG` and `ECG`). The publication describes recording from 64 scalp electrodes referenced to FCz; in the files two of the 64 amplifier channels carry the `EOG` and `ECG` labels, and the reference electrode FCz is not stored as a channel.

## Other content

- `derivatives/neuralreport/`: an automated signal-quality summary (HTML report and JSON summary) computed by NEMAR from the converted recordings. It is not part of the source record.

## Ethics

`EthicsApprovals` quotes the publication (section 2.1): "The study was carried out in line with the Declaration of Helsinki and was approved by the ethics committee of the Faculty of Social and Behavioral Sciences of the Friedrich Schiller University Jena."

## Citation

Please cite the source record (Schmidt, 2021, "Post-hypnotic Suggestions of Safety and Neuronal Signals of Reward Sensitivity", https://doi.org/10.5281/zenodo.5233656) and the publication (Böhmer & Schmidt, 2022, https://doi.org/10.1111/psyp.14015).
