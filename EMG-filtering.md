EMG signals come from motor units (MUs) which have different frequencies and waveforms.

'Slow' MUs have a slower waveform, lower frequencies. The highest frequency MU cannot fire more than ~200Hz.

EMG waveforms can be decomposed into a range of frequencies (e.g., using a Fourier transform), with most power between ~25 and 250Hz, and the most useful power <150Hz.

<br>

## Effects of the body on EMG signals

The skin is a low-pass filter, letting out only the lower frequency signals, so surface EMG will have lower frequency content than an in-dwelling intra-muscular electrode. Because of differences in muscles, skin, body fat, the absolute values of EMG signals are not very informative. Some measure of maximal EMG per muscle, per participant, and time-point is needed to overcome these subject- and time-specific differences.

<br>

## MEP frequency content

MEPs from three groups of participants were analysed by [Machetanz et al 2021](https://doi.org/10.3389/fneur.2020.633224). MEPs contained most power between 30 and 300Hz.

<br>

## Software (digital) filters

An ideal 'brick wall' filter would keep all the signal of interest with no distortion, but reject & fully-attenuate everything outside of this.

In reality, there is a transition-band or a roll-off in the frequency, such that the signal is attenuated more for frequencies further from the cutoff frequency.

The steepness of the transition zone is determined by the filter order (1st, 2nd, 3rd, etc). In a hardware (analogue) filter, order is achieved with more transistors. In a software (digital) filter, this is done mathematically.

As order increases, there is more 'ripple', both in the passband (the frequencies you want) and the stopband (the frequencies you don't want).


## Code

A Matlab script to apply digital filters to EMG data is in the [TMSMultiLab code repository](https://github.com/TMSMultiLab/TMSMultiLab/tree/main/Analysis/Matlab)
