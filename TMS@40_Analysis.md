Themes of the [TMS@40 Workshop](https://github.com/TMSMultiLab/TMSMultiLab/wiki/TMS@40#themes)

These notes were made during a [TMSMultiLab Meeting](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Meetings). The notes have since been written up into the [TMS@40 Briefing pack](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Meetings/2025_04_23_TMS%4040_Briefing.pdf)
***
- How should data from TMS experiments be analysed?
- What meta-data, pre-processing, summary, & group statistical analyses are appropriate?
- How can we incentivise fully-open sharing of data & code?
***
We need TWO separate (sets of) sub-themes, so that the two groups are working mostly independently
***
## Covariates to include in your models (what should we be measuring?)
- sham effectiveness/detection
- participant annoyance/discomfort/tolerance
- e-field model parameters
- TMS intensity
- fatigue, time-of-day, sleep (eg, during sleep studies [@FBreuer](https://github.com/F-Breuer))
- caffeine, recreational substances [Turco et al. 2020](https://doi.org/10.3390/brainsci10100751)
- posture; supine vs sitting up
- experience of the subject in prior TMS experiments

## attention
- fixation vs. free-view
- eyes closed vs open; this may have no effect - [@RMcM-Physiol](https://github.com/RMcM-Physiol)

## What can go wrong...
- coil movement, robot/non; how to use coil position as covariate / thresholds

## How TMS changes behaviour
- how to relax(!); instructions given &amp; effects on TMS parameters
- pulses at different times, Ps respond at/after last pulse in train; Ps wait/change behaviour
- how does TMS change the behaviour we're trying to measure (regardless of brain area!)
- low/high intensity | randomness | timing of TMS - better or worse

## Capturing change over time
- dynamics
- learning rate, dynamics
- washout periods
- relative to baseline
- relative to M-wave

## Pre-processing of (EMG) data
- [Zschorlich et al. (2021)](https://doi.org/10.3390/brainsci11091118)
- cleaning
- thresholds for rejection
- baseline criteria
- throwing away data
- effect of precontraction
- filtering (bandpass, 10-500Hz most EMG energy), MEPS (at last 1000) 2000 Hz); [Nikolov et al. 2021](https://doi.org/10.3389/fnins.2021.665258)

## Stats
- avoiding ratios as measures (conditioned / unconditioned), wandering denominators
- effects of relative position on input-output curve; general problem of dynamic range of responses
- going beyond pre/post subtraction methods and beyond ANOVA (i.e., where ANOVA is not enough: multi-level, unbalanced, nested, trials)
- multi-level modelling of TMS data (using R, GLMM, etc)