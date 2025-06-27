# Electromyography (EMG)

Many TMS projects will record EMG data from one or more muscles. EMG is a whole research field in itself, and there are many ways to optimise your recordings and data. International guidelines and [standards](https://isek.org/emg-standards/) should be consulted for authoritative guidance.

See also:

[EMG de-noising](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG-denoising) - [EMG hardware setup](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG-hardware-setup) - [EMG filtering](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG-filtering) - [EMG amplitude normalization](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG-amplitude-normalisation) - [Motor evoked potentials (MEPs)](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEPs) - [M-waves](https://github.com/TMSMultiLab/TMSMultiLab/wiki/M%E2%80%90wave) - [F-waves](https://github.com/TMSMultiLab/TMSMultiLab/wiki/F%E2%80%90wave) - [H-reflexes](https://github.com/TMSMultiLab/TMSMultiLab/wiki/H%E2%80%90reflex)

<br>

## Introduction to EMG

### Motor units
A single motor neuron activates multiple fibres in the target muscle

### Surface EMG
sEMG is a summation of multiple motor unit action potentials - different shapes, latencies, and waveforms will be superimposed to create the compound muscle action potential (CMAP) recorded with sEMG. the CMAP is also called an M-wave, and the maximal M-wave when all motor units are contributing is the MMAX.

### What contributes to the surface EMG amplitude?

* How many motor units are contributing? Could be voluntary intensity, or evoked intensity
* Subject characteristics - skin impedance, subcutaneous thickness, muscle size, shape and fibre orientation
* Electrode set-up - type (shape, size), where on muscle, montage, inter-electrode distance
* Acquisition and processing (hardware gain/amg, filtering, software filtering)

|Electrode type|Effect|
|-|-|
|Fixed bar pre-amplified electrode|larger amplitude|
|Snap-on disposable electrode|smaller amplitude|

|Electrode location|Effect|
|-|-|
|Muscle belly|larger amplitude|
|Distal muscle/tendon|smaller amplitude|

e.g., when positioning electrodes, measure between two anatomical points, and use a constant position

<br>

|Inter-electrode distance|Effect|
|-|-|
|1cm|smaller amplitude|
|3cm|medium amplitude|
|6cm|larger amplitude|

e.g., when positioning electrode, go the same distance either side of the identified point on the muscle

<br>

|Electrode orientation|Effect|
|-|-|
|Parallel|larger amplitude|
|Perpendicular|smaller amplitude|


<br>

## Published guidelines
### Consensus for Experimental Design in Electromyography (CEDE)

The CEDE project (see this [editorial](https://doi.org/10.1016/j.jelekin.2019.07.013) has produced detailed guidance on EMG methods, many of which may be of use to TMS researchers:

[Reporting checklist](https://doi.org/10.1016/j.jelekin.2024.102874), Besomi et al. (2024)

[Single motor unit](https://doi.org/10.1016/j.jelekin.2022.102726), Martinez-Valdes et al. (2023)

[High-density surface electromyography](https://doi.org/10.1016/j.jelekin.2022.102656), Gallina et al. (2022)

[Terminology](https://doi.org/10.1016/j.jelekin.2021.102565), McManus et al. (2021)

[Amplitude normalization](https://doi.org/10.1016/j.jelekin.2020.102438), Besomi et al. (2020)

[Electrode selection](https://doi.org/10.1016/j.jelekin.2019.07.008), Besomi et al. (2019)

### Other guidance

[SENIAM](https://seniam.org/) - Surface ElectroMyoGraphy for the Non-Invasive Assessment of Muscles (European consortium). The website says it poses a security risk, but is OK.

[Guidelines for human electromyographic research](https://doi.org/10.1111/j.1469-8986.1986.tb00676.x), Friedlund & Caccioppo (1986)

Background & tutorials from elsewhere: [on Wikipedia](https://en.wikipedia.org/wiki/Electromyography) - [from Delsys](https://www.delsys.com/downloads/TUTORIAL/semg-detection-and-recording.pdf) - [Presentation by David Groh](https://www.slideserve.com/huyen/electromyography-emg-instrumentation)

<br>

## Hardware manufacturers

[AD Instruments](https://www.adinstruments.com) - [BioPac](https://www.biopac.com/) - [Cambridge Electronic Design](https://ced.co.uk/) - [Delsys](https://delsys.com/)

<br>

## Software
[LabChart](https://www.adinstruments.com) - [Signal / Spike](https://ced.co.uk/) - [Trigno](https://delsys.com)

<br>

## Consumables

For surface EMG: Abrasive pads, Alcohol wipes, (Disposable) electrodes

<br>

## Electrode placement
Good placement of electrodes ensures you get the best signal from the muscle(s) of interest. For surface EMG, an atlas like [Cram's Introduction to Surface Electromyography](https://www.abebooks.co.uk/servlet/SearchResults?kn=Cram%27s%20introduction%20to%20surface%20electromyography) is really useful. Here is some [more guidance](https://doi.org/10.1016/s1050-6411(00)00027-4).

The image below is taken from this atlas, showing the first dorsal interosseus muscle:

<img src="https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Docs/FDI_electrode_placement.png" alt="Placement of bipolar EMG electrodes on the FDI muscle" width="100px">

**Surface ElectroMyoGraphy for the Non-Invasive Assessment of Muscles (SENIAM)** have produced recommended electrode placement standards for many muscles in the human body. These guidelines can be found here:  [SENIAM](https://seniam.org/)