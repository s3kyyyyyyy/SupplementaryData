# Self-collected sEMG recordings

This deposit contains 120 time-cued segments of forearm surface electromyography (sEMG): 36 action segments organized according to the Table 6 protocol and 84 additional recordings retained as reserve data.

| File                                                         | Recording source        | Role in this deposit | Repetitions per gesture | Action segments |
| ------------------------------------------------------------ | ----------------------- | -------------------- | ----------------------- | --------------- |
| `session_01.npz`                | Session 01     | Adaptation grouping  | 1                       | 6               |
| `session_02.npz`                         | Session 02  | Evaluation grouping  | 5                       | 30              |
| `session_03.npz` | Session 03 | Reserve recordings   | 4                       | 24              |
| `session_04.npz`                 | Session 04 | Reserve recordings   | 10                      | 60              |

## Table 6 protocol and reported result

These self-collected recordings are the source data for the experiment reported in Table 6. One repetition of each of the six gestures was used for adaptation (6 trials in total), and five repetitions per gesture were used for independent evaluation (30 trials in total). The manuscript reports a recognition accuracy of **96.67%**, corresponding to **29 correctly classified trials out of 30**.

## Data format

The `gestures` array has one row per sample and eight columns in acquisition channel order. Recording frequency is 1,000 Hz (`fs`). These are the waveforms saved by the acquisition software, which already applied filtering before export; a physical amplitude unit is not recorded. The `labels` array has one cue code per sample: **0** rest, **1** wrist extension, **2** wrist flexion, **3** ulnar deviation, **4** radial deviation, **5** fist clenching, and **6** hand opening.



trials.json lists the requested grouping, both local and source trial boundaries, and SHA-256 checksums. All sample indices are zero-based and follow the half-open convention (the end is excluded). Session 02 is split at source sample 32,000, so no samples are omitted or duplicated: the first slice includes the preceding rest and the rest immediately after round 1; the second slice starts at the first gesture of round 2. Recordings from different sessions were not concatenated.



The public NinaPro datasets are not included; see the official [NinaPro dataset index](https://ninapro.hevs.ch/index.html).
The original jujube photographs are provided as supplementary material for the vision component of the study. They are packaged separately from the self-collected sEMG recordings and can be downloaded as a ZIP archive from the **Releases** section of this repository.
