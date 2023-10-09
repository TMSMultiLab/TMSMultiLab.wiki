# Electromyography (EMG)

## Hardware

## Software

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

**Do not use a ~50Hz 'notch' filter!** The EMG signal and MEPs have a lot of information and energy in the ~25:250Hz range - you want to keep these frequencies.

For good definition of MEP onset, shape & amplitudes, you should sample data at at least 2000Hz. 1000Hz is just about OK; 4000Hz is very good.

## Measuring
### Amplitude
### Latency
### Area under the curve