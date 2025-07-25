What to do with your MEPs after they have been measured? See the [MEP post-processing](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEP-post-processing) page.

[are there any papers on MEP post-processing?]

MEP amplitude varies a lot across different muscles, with different TMS intensities, or [insert] reasons, may vary over time. Before testing any hypotheses, MEP amplitudes may need to be post-processed before statistical analysis. Some approaches are given below.

## Removing (linear) trends
If MEPs increase or decrease over the duration of an experimental block, removing these trends may increase your signal:noise ratio (by removing this extraneous variation). If your main statistical tests involve comparisons between conditions within the same block of trials, then removing linear trends is also likely to improve your statistical power.

Linear trends can be removed by computing the linear regression of MEP amplitude over time, then taking forward for analysis only the residuals (raw or standardized). These residuals will have a mean of zero, but you could re-scale them by adding the original mean MEP amplitude to all the MEPs. Using the standardized residuals will also re-scale the data so that the values analysed are in units of the normal distribution (ie Z-scores).

## Standardizing MEP amplitudes
Due to large differences between participants in the quality of MEP recordings, electrode placement, muscle size, or TMS efficacy (eg, the maximum MEP amplitude), many researchers standardize MEP amplitudes (ie, Z-score the data) so that the overall mean of each participant's data is zero and their standard deviation is 1. This will likely improve across-participant statistical power because the scale of differences between conditions will tend to be more closely matched across participants.

The Z-scores **must** be calculated across the whole dataset within one unit of measurement. For example, if you have two experimental conditions and each of 10 participants completed the experiment, the Z-scores must first be calculated for each participant, then the Z-scores can be analysed across the 10 participants and 2 conditions. At the participant level, Z-scores must be calculated by pooling all the data from all conditions which will be compared statistically. If you do not use all the data from each participant to create a Z-score, you will create systematic biases (double-dips, circular analyses).

If you have multiple muscles contributing MEPs, then the Z-scores can be calculated separately for each muscle and participant. This is because some muscles produce consistently larger MEPs than other muscles, so it makes sense to remove this (likely not of interest) variable from your data. If you do this, then you will no longer be able to detect simple differences in MEP size between muscles (because each muscle's mean is now zero).

## Accounting for differences in the EMG baseline before TMS