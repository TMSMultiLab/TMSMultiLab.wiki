# Introduction to electromyography (EMG)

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

## An EMG pipeline

1. Install [hardware](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG#hardware-manufacturers) & [software](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG#software)
2. [De-noise](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG-denoising) your testing environment
3. Prepare your participant
4. [Position electrodes](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG#electrode-placement)
5. Check signals
6. De-noise the participant / optimise signals
7. Collect data - monitor signals
8. Export data in a shareable format
9. [Preprocess](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG-filtering) your data
10. Process your data
11. [Normalise](https://github.com/TMSMultiLab/TMSMultiLab/wiki/EMG-amplitude-normalisation) your data

