[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002104-blue)](https://doi.org/10.82901/nemar.nm002104)

# Visual-Evoked Potential (VEP) Event-Related Files from the General Anesthesia and Brain Activity (GABA) Study and Infant Sibling Project (ISP)

This BIDS derivative dataset (`DatasetType: derivative`) contains **14 derived/simulated continuous EEG recordings** (`sub-01` through `sub-14`, 1 recording per subject, **0.1167 hours** total; `29.996 s` / ~30 s per recording) converted to BrainVision format (`.vhdr`, `.vmrk`, `.eeg`) from a 14-file subset of the **Infant Sibling Project (ISP) simulated VEP** files in Zenodo record `10.5281/zenodo.5931539` (version `1`, `CC-BY-4.0`).

## Source and Subset Scope

- **Upstream Record**: Monachino, A. D., Lopez, K. L., Underwood, E., Tao, A., Nelson, C., Berde, C., Cornelissen, L., Hensch, T., & Gabard-Durnam, L. *Visual-Evoked Potential (VEP) Event-Related Files from the General Anesthesia and Brain Activity (GABA) Study and Infant Sibling Project (ISP)*, Zenodo (`https://doi.org/10.5281/zenodo.5931539`, version `1`, `CC-BY-4.0`).
- **Included (ISP Simulated VEP Subset)**: 14 derived/simulated 30-second EEG recordings (`sub-01` to `sub-14`, `250.0 Hz`, `40` channels: 39 spatially-distributed channels plus `CZ`), corresponding to a 14-file subset of `sim-good_a.set`–`sim-good_p.set` (16 files) and/or `sim-artifact_a.set`–`sim-artifact_p.set` (16 files). As documented upstream, these files were created from 30-second ISP baseline EEG segments reduced to 39 spatially-distributed channels (plus `CZ`), with a simulated VEP waveform (`simulated_singleChan.set`, extracted from channel Oz of `simulated_full.set`) added to each channel (and artifact independent components added in `sim-artifact_*`), and subsequently converted to BrainVision format (`Manufacturer: Brain Products` in `*_eeg.json`).
- **Omitted**: The 5 raw 1000 Hz 128-channel EGI HydroCel recordings from the General Anesthesia and Brain Activity (GABA) study (`a.raw`–`e.raw`), the remaining ISP simulated `.set` files, `simulated_full.set`, `simulated_singleChan.set`, and the HAPPE+ER tutorial files (`HAPPE_pipelineQC_tutorial.csv`, `HAPPE_dataQC_tutorial.csv`, `allSubjects_generatedERPs_tutorial.csv`, `tutorial_SampleParameters.mat`, `tutorial_badChannels.xlsx`, `Tutorial.docx`) are not included in this release.

## Participants, Paradigm, and Recording Details

- **Participants**: 14 de-identified infant participants (`sub-01` through `sub-14`) from the Infant Sibling Project (ISP) simulated VEP subset (no personally identifying metadata included in `participants.tsv`).
- **Paradigm and Event Codes**: Simulated visual-evoked potential (VEP) event-related task (`task-task`). Each `*_events.tsv` (and matching `*_events.json` / `.vmrk` markers) records stimulus onset events at `0.5 s` intervals (`trial_type = VEP`, `value = 1`, `duration = 0.004 s`; corresponding `.vmrk` stimulus marker `S  1`).
- **Acquisition and Channels**: Derived continuous scalp EEG at **250.0 Hz** across **40 EEG channels** (`EEGChannelCount = 40`: 39 spatially-distributed channels plus `CZ`, BrainVision `.vhdr`/`.vmrk`/`.eeg`, with `space-CapTrak` electrode coordinates in `*_space-CapTrak_electrodes.tsv` and `*_space-CapTrak_coordsystem.json`).

## Ethics Approval

"The Infant Sibling Project was carried out in accordance with the recommendations of the Institutional Review Board at Boston University and Boston Children's Hospital (#X06-08-0374), with written informed consent from all caregivers prior to their child's participation in the study." (Source: `https://doi.org/10.5281/zenodo.5931539`)

## License

Released under **CC-BY-4.0** (see `LICENSE` and `dataset_description.json`), matching the upstream Zenodo record (`10.5281/zenodo.5931539`).

## File Layout

- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `README.md`, `LICENSE`: BIDS root metadata and official CC-BY-4.0 license text.
- `sub-01/`..`sub-14/`: Per-subject `sub-*_scans.tsv` (acquisition dates scrubbed to `n/a`) and `eeg/` subdirectories containing `*_task-task_eeg.{vhdr,vmrk,eeg,json}`, `*_channels.tsv`, `*_events.{tsv,json}`, and `*_space-CapTrak_{electrodes.tsv,electrodes.json,coordsystem.json}`.
- `derivatives/neuralreport/`: Quality-control report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
