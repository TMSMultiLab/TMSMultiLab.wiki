# Motor evoked potentials (MEPs)
MEPs are used in TMS for setting the intensity of TMS & as a measure of the excitability of the motor pathways between the nervous system and the muscle.

If you are using MEPs in your research, you need to know what they are, when and where you will find them, and how (for example) to distinguish between artefacts and the actual MEP.

[image of artefact versus MEP]

## MEPs from different muscles
'Textbook' MEPs, or those that appear in papers, are often very beautiful, single-phase, simple events. In reality, a wide range of sizes and shapes will be measured, depending on a number of factors, likely including:
* Muscle
* Body size
* Electrode placement
* TMS intensity

The following illustrate a range of MEPs recorded from different muscles:

[hand, arm, shoulder, leg MEPs]

## Stimulation
### Cortical
### Sub-cortical
### Peripheral

### ipsilateral MEPs (iMEPs)
Under certain conditions, MEPs may be produced by TMS applied over the ipsilateral motor cortex [citation needed]. Typically, this requires high TMS intensity (e.g., 200% RMT or 100% MSO), and voluntary activation of the muscle. [see also ipsilateral silent periods.]

iMEPs may be produced by neural connections to the opposite hemisphere, ipsilateral motor pathways, or the spread of current to the opposite hemisphere.

## Recording & filtering
Your hardware may come with some pre-set ranges for hardware filtering of EMG data. These will be (e.g.) from as lenient as 1-2000Hz or as strict as 25-250Hz.

Low-frequency noise (e.g. movement of body and EMG cables) can be reduced with a 'high-pass' filter (e.g., >1Hz)

High-frequency noise can be reduced with a 'low-pass' filter (e.g. <1000Hz)

### Electrical mains noise
**Do not use ~50Hz 'notch' filters!** (Or use with caution.) The EMG signal and MEPs have a lot of information and energy in the ~25:250Hz range - you probably want to keep these frequencies. TMS will create large transients / artefacts / large MEPs - which can result in long 'ripple' effects in your data, produced by the MEP and filter interacting, which can affect measurement of the MEP.

If you have a lot of ~50-60Hz electrical noise in your data you can/should:
1. Check your electrodes have not dried out or detached; secure electrodes & cables
2. Check for loose cable connections
3. Avoid coils & loops in the cables (or on your participant's body)
4. Move your participant away from sources of electrical noise (power points, power packs, appliances...)
5. Improve the skin preparation (cleaning, abrading)
6. Improve the insulation or use twisted-pair cables
7. Check whether shoes/clothing is producing static..?
8. Avoid touching your participant and/or conducting electrical noise to their body

For good definition of MEP onset, shape & amplitude, you should sample data at at least 2000Hz. 1000Hz is just about OK; 4000Hz is very good. The low-pass filter should be high - e.g., 1000 or 2000Hz with 2000 or 4000Hz sampling.

As well as the MEP itself, your choice of EMG filtering also substantially affects the artefacts produced by TMS in the EMG data. See the [artefacts](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Artefacts) page for more detail.

## Pre-processing
[are there any papers on MEP pre-processing?]

Whether any pre-processing of the EMG data is required before measuring MEPs may depend on what you will be measuring. If the EMG is not rectified (made all positive), and only the peak-to-peak MEP amplitude is required, then no pre-processing may be needed. By contrast, if the MEPs are to be rectified and averaged before measurement, then pre-processing (eg low-pass filtering) may improve the signal:noise ratio.

## Measuring

### Toolboxes
[Harquel et al. (2016)](https://hal.archives-ouvertes.fr/hal-01390016)

[Giridharan et al. (2019)](https://doi.org/10.3389/fninf.2019.00008)

### Amplitude
Perhaps the simplest approach is to define a temporal window (see Latency, below), and measure the maximum & minimum EMG signals within that window. The MEP amplitude is then just Max-Min. Unless there is a good reason to exclude data (e.g., technical failure), you should perform this analysis for all epochs, not just those in which you believe an MEP occurred.

### Latency
MEPs occur with very predictable latencies following TMS, depending primarily on the muscle location (i.e., distance from coil-to-muscle), but also (to a lesser extent), on TMS intensity & participant age. Certain diseases come with very prolonged MEP latencies.

[reference to norms needed]

|Body part|Muscles|Onset, ms|Offset, ms|Notes|
|---|---|---|---|---|
|Shoulder|Del, Pec|10-15?|||
|Upperarm|BB, TB|12-18?|||
|Forearm|BR, EDC, FDS |14-20?|||
|Hand|TE, APB, OP, FDI, ADM|20-26?|||

Various automated methods of measuring MEP latency are available. The 'Ground Truth' remains manual estimation by expert observers.

|Method|Citation|Resource|Preprocessing|Latency|
|---|---|---|---|---|
|DELMEP|[Milardovich et al. (2023)](https://doi.org/10.1038/s41598-023-34801-9)|[Github](https://github.com/connect2brain/delmep)|reject EMG>15uV before TMS<br>trimmed to 10:50ms post-TMS<br>smoothed with 9ms moving average<br>rectified<br>amplitude-normalised|deep learning perceptron network|
||[Bigoni et al. (2022)](https://doi.org/10.1088%2F1741-2552%2Fac636c)|[GitHub](https://www.github.com/clovbig/MEP_latency)|reject EMG with >25uV before TMS<br>trim to 10:50ms after TMS<br>differentiate(abs(EMG)) up to first peak (max or min)|first sample of the longest segment with a consecutive sequence of positive derivatives|
|Absolute Hard Threshold Estimator, AHTE|[Šoda et al. (2020)](https://doi.org/10.1109%2FACCESS.2020.3033075)|||first sample in EMG after TMS which is more than 10% of the abs(max(EMG)) away from mean(EMG) minus (arbitrary) 'magic number'||
|Statistical measures|[Šoda et al. (2020)](https://doi.org/10.1109%2FACCESS.2020.3033075)||differentiate(filter(EMG))|first sample in EMG after TMS above threshold*SD|
|Squared Hard Threshold Estimator, SHTE|[Šoda et al. (2020)](https://doi.org/10.1109%2FACCESS.2020.3033075)||as AHTE, but square the EMG first||
||[Tecuapetla-Trejo et al. (2021)](https://doi.org/10.1007/s11517-021-02315-z)||||
||[Kindred et al. (2021)](https://doi.org/10.1016/j.neulet.2021.135884)||||
|[SignalHunter|Souza et al. (2018)](https://doi.org/10.5281/zenodo.1326308)|find_latency.m|differentiate(moving average filter(EMG))|first sample >threshold.*SD minus (arbitrary) 'magic number'|
||[Sollmann et al. (2017)](https://doi.org/10.1186/s12868-016-0321-4)||||
||Huang G and Mouraux A 2015|||Statistical measure, using 5SD threshold|
||[Rábago et al. (2009)](https://doi.org/10.1016/j.clinph.2009.04.020)||||

### Area under the curve
### Model-based analysis

## Post-processing
What to do with your MEPs after they have been measured? See the [MEP post-processing](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEP-post-processing) page.


[are there any papers on MEP post-processing?]

MEP amplitude varies a lot across different muscles, with different TMS intensities, or [insert] reasons, may vary over time. Before testing any hypotheses, MEP amplitudes may need to be post-processed before statistical analysis. Some approaches are given below.

### Removing (linear) trends
If MEPs increase or decrease over the duration of an experimental block, removing these trends may increase your signal:noise ratio (by removing this extraneous noise). If your main statistical tests involve comparisons between conditions within the same block of trials, then removing linear trends is also likely to improve your statistical power.

Linear trends can be removed by computing the linear regression of MEP amplitude over time, then taking forward for analysis only the residuals (raw or standardized). These residuals will have a mean of zero, but you could re-scale them by adding the original mean MEP amplitude to all the MEPs. Using the standardized residuals will also re-scale the data so that the values analysed are in units of the normal distribution (ie Z-scores).

## Standardizing MEP amplitudes
Due to large differences between participants in the quality of MEP recordings, electrode placement, muscle size, or TMS efficacy (eg, the maximum MEP amplitude), many researchers standardize MEP amplitudes (ie, Z-score the data) so that the overall mean of each participant's data is zero and their standard deviation is 1. This will likely improve across-participant statistical power because the scale of differences between conditions will tend to be more closely matched across participants.

The Z-scores **must** be calculated across the whole dataset within one unit of measurement. For example, if you have two experimental conditions and each of 10 participants completed the experiment, the Z-scores must first be calculated for each participant, then the Z-scores can be analysed across the 10 participants and 2 conditions. At the participant level, Z-scores must be calculated by pooling all the data from all conditions which will be compared statistically. If you do not use all the data from each participant to create a Z-score, you will create systematic biases (double-dips, circular analyses).

If you have multiple muscles contributing MEPs, then the Z-scores can be calculated separately for each muscle and participant. This is because some muscles produce consistently larger MEPs than other muscles, so it makes sense to remove this (likely not of interest) variable from your data. If you do this, then you will no longer be able to detect simple differences in MEP size between muscles (because each muscle's mean is now zero).

