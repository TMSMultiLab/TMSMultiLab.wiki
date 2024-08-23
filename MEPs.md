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
Electrical (or magnetic) stimulation of peripheral nerves can be used to evoke muscle responses that reflect motor, sensory, or sensory-motor activity in the periphery (ie, the spinal cord and its inputs and outputs). M-waves reflect activation of the motor nerves. H-reflexes reflect spinal sensory-motor integration, and F-waves reflect motor outputs after maximum-stimulation of the motor nerve.

#### M-waves
Electrical (or magnetic) stimulation of peripheral (motor or mixed) nerves can induce MEPs (called **M-waves**) in [muscles innervated by the motor nerve](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Nerves-&-Muscles). For example, electrical stimulation of the median nerve can induce M-waves in the muscles of the thenar eminence (APB, OP).

#### H-reflexes
Electrical (or magnetic) stimulation of peripheral (sensory or mixed) nerves at relatively low intensities can induce sensory-evoked MEPs (called **H-reflexes**) in (some) muscles near to the stimulated site. These are produced by the action potentials travelling up the sensory nerve to the spinal cord and evoking a reflex-like motor response in the muscle. It is similar to the tendon-reflex or stretch-reflex, and is taken as an index of sensory-motor integration at the spinal level. It is known to be spinal because the latency of the H-reflex is around ~28ms in hand muscles. This latency is too short for any other part of the nervous system to contribute (it takes sensory signals around ~12ms to reach the spine, several milliseconds of spinal processing, and at least another ~12ms for the motor signals to reach the muscle).

#### F-waves
[insert explanation here...]

#### Triple stimulation technique
[insert explanation here...]

### ipsilateral MEPs (iMEPs)
Under certain conditions, MEPs may be produced by TMS applied over the ipsilateral motor cortex [citation needed]. Typically, this requires high TMS intensity (e.g., 200% RMT or 100% MSO), and voluntary activation of the muscle. [see also ipsilateral silent periods.]

iMEPs may be produced by neural connections to the opposite hemisphere, ipsilateral motor pathways, or the spread of current to the opposite hemisphere.

## Recording & filtering
Your hardware may come with some pre-set ranges for hardware filtering of EMG data. These will be (e.g.) from as lenient as 1-2000Hz or as strict as 25-250Hz.

Low-frequency noise (e.g. movement of body and EMG cables) can be reduced with a 'high-pass' filter (e.g., >1Hz).

High-frequency noise can be reduced with a 'low-pass' filter (e.g. <1000Hz).

For good definition of MEP onset, shape & amplitude, you should sample data at at least 2000Hz. 1000Hz is just about OK; 4000Hz is very good. The low-pass filter should be high - eg, 1000 or 2000Hz with 2000 or 4000Hz sampling.

As well as the MEP itself, your choice of EMG filtering also substantially affects the artefacts produced by TMS in the EMG data. See the [artefacts](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Artefacts) page for more detail.

Filters are there to remove noise **after** it has affected your data. Much better to remove electrical noise **before** you record the data. See this page for more:

### [Electrical mains noise](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Electrical-noise)

## Pre-processing
[are there any papers on MEP pre-processing?]

Whether any pre-processing of the EMG data is required before measuring MEPs may depend on what you will be measuring. If the EMG is not rectified (made all positive), and only the peak-to-peak MEP amplitude is required, then no pre-processing may be needed. By contrast, if the MEPs are to be rectified and averaged before measurement, then pre-processing (eg low-pass filtering) may improve the signal:noise ratio.

## Measuring

### Toolboxes
[Harquel et al. (2016)](https://hal.archives-ouvertes.fr/hal-01390016)

[Giridharan et al. (2019)](https://doi.org/10.3389/fninf.2019.00008)

### MEP amplitude
Perhaps the simplest approach is to define a temporal window (see Latency, below), and measure the maximum & minimum EMG signals within that window. The MEP amplitude is then just Max-Min. Unless there is a good reason to exclude data (e.g., technical failure), you should perform this analysis for all epochs, not just those in which you believe an MEP occurred.

### [MEP Latency](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEP-latency)

### Area under the curve
### Model-based analysis

### [MEP post-processing](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEP-post-processing)