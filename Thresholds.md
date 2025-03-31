# Resting motor threshold (RMT)
RMT can be measured in two main ways: using motor-evoked potentials ([MEPs](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEPs)) or visible twitches.

## MEPs
Typically, the presence of a MEP in the electromyographic ([EMG](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG)) signal above a certain peak-to-peak amplitude is used to estimate RMT.

### Time-window
A time-window of ~10 to 50 ms after TMS is often used for hand and forearm muscles. Muscles nearer the brain (eg, upper arm, shoulder, neck, face) will need an earlier time-window; muscles further from the brain (eg, legs) will need a later time-window.

Researchers typically leave at least 5 seconds between sequential pulses of TMS to avoid any build-up of effects over time. Randomly varying the timing over several seconds (e.g., 5-10s inter-pulse intervals) will also reduce participants' expectation of the TMS.

### Criterion
Typically, peak-to-peak EMG changes of >50uV (0.05mV) within the time-window are used to indicate the presence of an MEP. This is typically measured using a single pair of surface EMG electrodes.

Depending on the quality of the recording (eg, electrode placement, signal-to-noise ratio, intrinsic noise in the hardware, hardware gain settings), MEPs smaller than this can be visible; MEPs derived from average EMG traces can be visible at even less than 50uV (and lower with more repetitions).

You may also be able to detect MEPs below the noise level of your system by using more [sophisticated MEP detection methods](https://doi.org/10.1088/1741-2552/ac7dfc).

Depending on the muscle, MEPs of 50uV amplitude may represent different portions of the input-output response curve.

Because of the above, there is nothing special about an amplitude of 50uV. It should be seen as an approximate criterion for the lowest-level of responsiveness of the cortico-spinal system. Sometimes you will need to use a higher criterion, and sometimes you could go lower.

## Visible twitches
In the absence of EMG, a visible twitch of the target muscle can be used instead. Since small MEPs are typically not visible as movements, RMT from MEPs will typically be lower than from visible twitches [citation needed]. Assessing visible twitches also depends on the expertise of the experimenter, for example in timing, muscle specificity, and amplitude.

## Threshold methods

### Relative frequency method
Following [Rossini et al. (1994)](https://doi.org/10.1016/0013-4694(94)90029-9), if 5 MEPs are detected out of a series of 10 TMS pulses, the threshold is recorded. From [Rossini et al. (2015)](https://doi.org/10.1016/j.clinph.2015.02.001), 10 out of 20 TMS pulses is recommended. In practice, authors rarely report exactly how many pulses were used in assessing RMT in each participant. Personally (NPHolmes), we typically require 4, 5, or 6 MEPs out of a sequence of 10 (or exactly 3 out of 5) to set threshold for a particular location. We place [this poster](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Docs/TMSMultiLab_Threshold_Flowchart.pdf) ([original version for editing](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Docs/TMSMultiLab_Threshold_Flowchart.odg)) in the lab to guide researchers in applying the standard threshold alrogithm.

### Staircase, or Parameter estimation by sequential testing (PEST) methods
PEST uses statistical methods to estimate a participant's threshold based on the available data. PEST may require fewer TMS pulses overall (and less time) than the relative frequency methods [citation needed]. Available approaches are:

MTAT 2 - 

QUEST - implemented in Matlab and PsychToolBox 3.

***
# Active motor threshold (AMT)
During muscle contraction and movement, motor thresholds will likely be (much) lower than while at rest.

## Isometric contraction
Typically, participants are asked to maintain a steady contraction of a muscle or body part. This is often reported as 20% maximal voluntary contraction (20%MVC), or 10%. Compliance with this may be better if participants are allowed to view (and/or hear) the EMG activity on screen or speakers.

## Natural movement
[Holmes et al. (2024)](https://doi.org/10.1152/jn.00369.2023) found that motor thresholds during natural movement (e.g. a manual dexterity pegboard task) were ~61% of the resting motor threshold. Active motor threshold depends on the active task, whether isometric contraction or natural movement.

## Criterion
MEPS >200uV peak-to-peak are often used for AMT. The time-window should be the same as for RMT. MEPs will be larger (and likely with more complex waveforms) during movement. Latencies may be slightly earlier than for RMT (eg, by up to 4ms).

***
## Phosphene threshold
After various papers claiming that phosphene thresholds were (or were not) correlated with motor cortex thresholds, there is a medium-sized correlation between motor and visual thresholds ([Phylactou et al 2024](https://doi.org/10.1016/j.pnpbp.2024.111020)).

## 'Localiser' tasks
### Saccades
### Somatosensory cortex
### Cognitive tasks