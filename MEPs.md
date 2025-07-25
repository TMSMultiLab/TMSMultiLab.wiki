# Motor evoked potentials (MEPs)
MEPs are used in TMS for setting the intensity of TMS & as a measure of the excitability of the motor pathways between the nervous system and the muscle.

If you are using MEPs in your research, you need to know what they are, when and where you will find them, and how (for example) to distinguish between artefacts and the actual MEP.

[image of artefact versus MEP]

Do we need more standardisation? [Valente et al. 2024](https://doi.org/10.3389/fnhum.2024.1488438)

## What is a MEP?

MEPs are compound muscle action potentials (CMAPs), just like voluntary ones, but produced by a stimulus - e.g., TMS.


## MEPs from different muscles
'Textbook' MEPs, or those that appear in papers, are often very beautiful, single-phase, simple events. In reality, a wide range of sizes and shapes will be measured, depending on a number of factors, likely including:
* Muscle
* Body size
* Electrode placement
* TMS intensity
* Muscle activity

The following illustrate a range of MEPs recorded from different muscles:

[hand, arm, shoulder, leg MEPs]

## Stimulation

### TMS Intensity

### Cortical

### Sub-cortical

### Peripheral
Electrical (or magnetic) stimulation of peripheral nerves can be used to evoke muscle responses that reflect motor, sensory, or sensory-motor activity in the periphery (ie, the spinal cord and its inputs and outputs). [M-waves](https://github.com/TMSMultiLab/TMSMultiLab/wiki/M%E2%80%90wave) reflect direct activation of the muscle via a motor nerve. [H-reflexes](https://github.com/TMSMultiLab/TMSMultiLab/wiki/H%E2%80%90reflex) reflect spinal sensory-motor integration, and [F-waves](https://github.com/TMSMultiLab/TMSMultiLab/wiki/F%E2%80%90wave) reflect motor outputs after maximum-stimulation of the motor nerve.

#### Triple stimulation technique
[link to a page]

### ipsilateral MEPs (iMEPs)
Under certain conditions, MEPs may be produced by TMS applied over the ipsilateral motor cortex. See [main page](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Ipsilateral-motor-evoked-potentials-(iMEPs)).

## Recording & filtering
Your hardware may come with some pre-set ranges for hardware filtering of EMG data. These will be (e.g.) from as lenient as 1-2000Hz or as strict as 25-250Hz.

Low-frequency noise (e.g. movement of body and EMG cables) can be reduced with a 'high-pass' filter (e.g., >1Hz).

High-frequency noise can be reduced with a 'low-pass' filter (e.g. <1000Hz).

For good definition of MEP onset, shape & amplitude, you should sample data at at least 2000Hz. 1000Hz is just about OK; 4000Hz is very good. 

As well as the MEP itself, your choice of EMG filtering also substantially affects the artefacts produced by TMS in the EMG data.

See the [EMG denoising](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG-denoising), [EMG filtering](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG-filtering), [EMG baseline](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG-baseline), and [artefacts](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Artefacts) pages for more details.

## Pre-processing
[are there any papers on MEP pre-processing?]

Whether any pre-processing of the EMG data is required before measuring MEPs may depend on what you will be measuring. If the EMG is not rectified (made all positive), and only the peak-to-peak MEP amplitude is required, then no pre-processing may be needed. By contrast, if the MEPs are to be rectified and averaged before measurement, then pre-processing (eg low-pass filtering) may improve the signal:noise ratio.

### Rectification

### Normalisation

## Measuring

MEPs can be detected in various ways, including even below the typical noise levels of some hardware [Li et al. 2022](https://doi.org/10.1088/1741-2552/ac7dfc)

### Toolboxes
[Nguyen et al., 2025](https://doi.org/10.3389/fnins.2024.1415257) - [MEPFeatX github](https://github.com/NeuromodulationUEF/MEPFeatX)

[Milardovich et al., 2023](https://doi.org/10.1038/s41598-023-34801-9) - DELMEP (deep learning)

[Skelly et al., 2020](https://doi.org/10.1016/j.brs.2020.09.012) - MEP-ART

[Giridharan et al., 2019](https://doi.org/10.3389/fninf.2019.00008) - Motometrics (recruitment curves)

[Jackson & Greenhouse, 2019](https://doi.org/10.3389/fnins.2019.00975) - VETA

[Mullins and Hanlon, 2016](https://doi.org/10.1016/j.brs.2015.11.009) - MAVIN

[Harquel et al., 2016](https://hal.archives-ouvertes.fr/hal-01390016) - CortExTool

### MEP amplitude
Perhaps the simplest approach is to define a temporal window (see Latency, below), and measure the maximum & minimum EMG signals within that window. The MEP amplitude is then just Max-Min. Unless there is a good reason to exclude data (e.g., technical failure), you should perform this analysis for all epochs, not just those in which you believe an MEP occurred.

### [MEP Latency](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEP-latency)

### Area under the curve

### Model-based analysis

### [MEP post-processing](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEP-post-processing)