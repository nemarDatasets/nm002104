# Visual-Evoked Potential (VEP) Event-Related Files from the General Anesthesia and Brain Activity (GABA) Study and Infant Sibling Project (ISP)

This BIDS dataset contains **14 raw continuous EEG recordings** (`sub-01` through `sub-14`, 1 recording per subject, **0.1167 hours** total; ~30 s per recording) converted to BrainVision format (`.vhdr`, `.vmrk`, `.eeg`) from the HAPPE 2.0 General Anesthesia and Brain Activity (GABA) study subset of Zenodo record `10.5281/zenodo.5931539` (version `1`, `CC-BY-4.0`).

## Source and Subset Scope

- **Upstream Record**: Monachino, A. D., Lopez, K. L., Underwood, E., Tao, A., Nelson, C., Berde, C., Cornelissen, L., Hensch, T., & Gabard-Durnam, L. *Visual-Evoked Potential (VEP) Event-Related Files from the General Anesthesia and Brain Activity (GABA) Study and Infant Sibling Project (ISP)*, Zenodo (`https://doi.org/10.5281/zenodo.5931539`, version `1`, `CC-BY-4.0`).
- **Included**: 14 raw infant VEP EEG recordings from the GABA subset (`sub-01` to `sub-14`).
- **Omitted**: Preprocessed/derived outputs and additional ISP files from the upstream record are not included in this raw GABA subset release.

## Participants, Paradigm, and Recording Details

- **Participants**: 14 de-identified infant participants (`sub-01` through `sub-14`) from the GABA study (no personally identifying metadata included in `participants.tsv`).
- **Paradigm and Event Codes**: Visual-evoked potential (VEP) event-related task (`task-task`). Each `*_events.tsv` (and matching `*_events.json` / `.vmrk` markers) records stimulus onset events at `0.5 s` intervals (`trial_type = VEP`, `value = 1`, `duration = 0.004 s`; corresponding `.vmrk` stimulus marker `S  1`).
- **Acquisition and Channels**: Continuous scalp EEG recorded at **250.0 Hz** across **40 EEG channels** (`EEGChannelCount = 40`, Brain Products format converted to BrainVision `.vhdr`/`.vmrk`/`.eeg`, with `space-CapTrak` electrode coordinates in `*_space-CapTrak_electrodes.tsv` and `*_space-CapTrak_coordsystem.json`).

## Ethics Approval

Approved by the Institutional Review Boards of Boston Children's Hospital and Boston University (IRB #X06-08-0374); written informed consent was obtained from caregivers prior to participation (Source: https://doi.org/10.5281/zenodo.5931539).

## License

Released under **CC-BY-4.0** (see `LICENSE` and `dataset_description.json`), matching the upstream Zenodo record (`10.5281/zenodo.5931539`).

## File Layout

- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `README.md`, `LICENSE`: BIDS root metadata and official CC-BY-4.0 license text.
- `sub-01/`..`sub-14/`: Per-subject `sub-*_scans.tsv` (acquisition dates scrubbed to `n/a`) and `eeg/` subdirectories containing `*_task-task_eeg.{vhdr,vmrk,eeg,json}`, `*_channels.tsv`, `*_events.{tsv,json}`, and `*_space-CapTrak_{electrodes.tsv,electrodes.json,coordsystem.json}`.
- `derivatives/neuralreport/`: Quality-control report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
