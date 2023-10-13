# Electromyography (EMG)
Background & tutorials

[on Wikipedia](https://en.wikipedia.org/wiki/Electromyography)

[from Delsys](https://www.delsys.com/downloads/TUTORIAL/semg-detection-and-recording.pdf)

[Presentation by David Groh](https://www.slideserve.com/huyen/electromyography-emg-instrumentation)

## Published guidelines
The Consensus for Experimental Design in Electromyography (CEDE; see this [editorial](https://doi.org/10.1016/j.jelekin.2019.07.013)) project has produced detailed guidance on EMG methods, some of which may be of use to TMS researchers:

[Single motor unit](https://doi.org/10.1016/j.jelekin.2022.102726), Martinez-Valdes et al. (2023)

[High-density surface electromyography](https://doi.org/10.1016/j.jelekin.2022.102656), Gallina et al. (2022)

[Terminology](https://doi.org/10.1016/j.jelekin.2021.102565), McManus et al. (2021)

[Amplitude normalization](https://doi.org/10.1016/j.jelekin.2020.102438), Besomi et al. (2020)

[Electrode selection](https://doi.org/10.1016/j.jelekin.2019.07.008), Besomi et al. (2019)

<br/>

[Guidelines for human electromyographic research](https://doi.org/10.1111/j.1469-8986.1986.tb00676.x), Friedlund & Caccioppo (1986)

## Hardware

## Software

## Consumables

## Electrode placement
Good placement of electrodes ensures you get the best signal from the muscle(s) of interest. For surface EMG, an atlas like [Cram's Introduction to Surface Electromyography](https://www.abebooks.co.uk/servlet/SearchResults?kn=Cram%27s%20introduction%20to%20surface%20electromyography) is really useful.

The image below is taken from this atlas, showing the first dorsal interosseus muscle:

<img src="https://github.com/TMSMultiLab/TMSMultiLab/blob/main/EMG/FDI_electrode_placement.png" alt="Placement of bipolar EMG electrodes on the FDI muscle" width="100px">

# Motor evoked potentials (MEPs)
MEPs are used in TMS for setting the intensity of TMS & as an measure of the excitability of the motor system.

## Stimulation
### Cortical
### Sub-cortical
### Peripheral

## Recording & filtering
Your hardware may come with some pre-set ranges for hardware filtering of EMG data. These will be (e.g.) from as lenient as 1-2000Hz or as strict as 25-250Hz.

Low-frequency noise (e.g. movement of body and EMG cables) can be reduced with a 'high-pass' filter (e.g., >1Hz)

High-frequency noise can be reduced with a 'low-pass' filter (e.g. <500Hz)

### Electrical mains noise
**Do not use ~50Hz 'notch' filters!** (Or use with caution.) The EMG signal and MEPs have a lot of information and energy in the ~25:250Hz range - you probably want to keep these frequencies. TMS will create large transients / artefacts / large MEPs - which can result in long 'ripple' effects in your data, produced by the filter, which can affect measurement of the MEP.

If you have a lot of ~50-60Hz electrical noise in your data you can/should:
1. Check your electrodes have not dried out or detached; secure electrodes & cables
2. Check for loose cable connections
3. Avoid coils & loops in the cables (or on your participant's body)
4. Move your participant away from sources of electrical noise (power points, power packs, appliances...)
5. Improve the skin preparation (cleaning, abrading)
6. Improve the insulation or use twisted-pair cables
7. Check whether shoes/clothing is producing static..?
8. Avoid touching your participant and/or conducting electrical noise to their body

For good definition of MEP onset, shape & amplitude, you should sample data at at least 2000Hz. 1000Hz is just about OK; 4000Hz is very good.

## Measuring
### Amplitude
### Latency
### Area under the curve