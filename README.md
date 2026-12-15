[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001645-blue)](https://doi.org/10.82901/nemar.nm001645)

This dataset contains raw SSVEP EEG recordings from 104 participants across 148 baseline and follow-up recordings, converted from S2VEEG Figshare version 4 into BIDS.

# Steady-State Visual-Evoked EEG Dataset for Visual Function Assessment via Biomarker Extraction

Source registry title: Steady-State Visual-Evoked EEG Dataset for Visual Function Assessment via Biomarker Extraction. Creator: Qilin Li. Pinned release: https://doi.org/10.6084/m9.figshare.30404914.v4, https://figshare.com/articles/dataset/30404914/4. License: CC-BY-4.0, independently verified in the version DOI DataCite rights because the Figshare API license fields are empty.

All 148 BDF recordings are converted. The source archive Normal.zip supplies 30 control recordings; the source archive Amblyopia.zip supplies 60 pre-treatment and 30 post-treatment recordings; the source archive IXT.zip supplies 14 pre-treatment and 14 post-treatment recordings. Cohorts remain separate through normal, amblyopia and ixt subject prefixes. Within a cohort, source Sub-xx identifiers retain identity across pre and post sessions, consistent with the paper's description of unique subject identifiers. The baseline session denotes the control measurement; pre and post denote the source treatment phases. This gives 104 distinct participants, matching the source.

Only SSVEP recordings are deposited in this source release. Resting-state and transient VEP tasks described in the wider protocol are not included. The task label ssvep denotes the grating contrast-reversal paradigm described in the paper. Source archives and original directory layout are replaced by BIDS directories. code_SDATA.zip, SW_Feature_zip.zip (including nested feature archives), Participants_information.csv, hospital_64.ced and README.txt are omitted; this README documents the conversion. No clinical or demographic tables, source code, derived feature arrays, images or documents are included.

Each file contains 73 stored channels: 64 scalp EEG channels, eight EXG auxiliary channels whose physiological types are unspecified, and one Status trigger channel. Original A/B/EXG names and signal samples are preserved. EEG and EXG units are microvolts from the BDF headers; Status units are unspecified. Acquisition and deposited sampling rates are 2048 Hz in every header. Total header-measured duration is 2.637500000 hours. All 148 converted BDF files have distinct MD5 checksums.

The paper explicitly identifies the BDF files as unprocessed recordings. Its common-average referencing, 0.3–50 Hz filtering, 200 Hz downsampling and ICA pipeline produces the omitted feature data and is not applied by this conversion. Source patient and recording text fields are anonymized and dates/times replaced with the standard anonymized header values. Signal payloads are unchanged. No electrode-coordinate mapping or reference montage is invented.

A total of 148 events are extracted from transitions in the original Status channel. MNE find_events with uint_cast=True decodes unsigned 16-bit Status transition values; no undocumented stimulus meanings are assigned. Events are point markers, with zero duration.

Ethics approval, quoted exactly from the associated paper: "This study adhered to the tenets of the Declaration of Helsinki, and the study protocol was reviewed and approved by the Zhongshan Ophthalmic Center Ethics Committee (Approval No. 2025KYPJ034)." The paper also states that consent authorized sharing de-identified clinical and EEG data in open-access scientific repositories. Paper: https://doi.org/10.1038/s41597-026-07517-4.
A sanitized NeuralReport QC summary is provided under derivatives/neuralreport/. These describe conversion QC, not additional source measurements.

The generated NeuralReport HTML visualization is omitted from this release; the JSON QC summary and report metadata are retained.
