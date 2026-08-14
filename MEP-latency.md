MEPs occur with very predictable latencies following TMS, depending primarily on the muscle location (ie, distance from coil-to-muscle), but also (to a lesser extent), on TMS intensity, TMS coil orientation, participant age, and possibly other factors. Certain diseases come with very prolonged MEP latencies.

## Norms for different muscles

[we need more data here!]

|Body part|Muscles|Onset, ms|Offset, ms|Notes|
|---|---|---|---|---|
|Shoulder|Del, Pec|10-15?|||
|Upperarm|BB, TB|12-18?|||
|Forearm|BR, EDC, FDS |14-20?|||
|Hand|TE, APB, OP, FDI, ADM|20-26?|||

# MEP onset (latency) measurement

## Manual methods

'Visual inspection' and manual judgements of MEP onset remain the 'ground truth' or 'gold standard' for most purposes.

[Need details on what is known about methods, reliability, constraints, here]

## Automated methods

Various automated methods of measuring MEP latency are available. A range of approaches has been taken by different groups and software implementations. The table below summarises what we know so far, and which algorithms and methods are available in the TMSMultiLab repository.

Once an algorithm has been designed, its performance against some standards needs to be assessed. [Performance metrics are discussed here](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEP-Latency-Performance-Metrics).

The following table lists algorithms in reverse date order, with sources, links and basic features.

| Method | Cite | Links| Sample | Filtering | Windows | Detection principles | Notes |
|-|-|-|-|-|-|-|-|
| Derivative ratio | [Boyles et al. 2026](https://doi.org/10.1038/s41598-026-61560-0) | [Code](https://doi.org/10.5281/zenodo.16966802)<br>Python 3.13.5 | N=3; FDI, APB, ADM, EDC, FDS, BB, TB, AD; Magstim 200^2 | 10-1000Hz; 2kHz | -250:500ms; -100:-1ms; 5:45ms | 1st sample w large ratio of pre:post sample slopes | 14 parameters; 3x human raters; |
| FeatX | [Nguyen et al. 2025](https://doi.org/10.3389/fnins.2024.1415257) | [Code](https://github.com/NeuromodulationUEF/MEPFeatX)<br>[Data](https://zenodo.org/records/8194967) | | | | | |
| DELMEP | [Milardovich et al. 2023](https://doi.org/10.1038/s41598-023-34801-9) | [Code](https://github.com/connect2brain/delmep) |  | <15uV pre; 9ms moving average; rectified; amp-normalised | 10:50ms | deep learning perceptron network |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

| Method | Citation | Resources | Preprocessing | Latency |
|-|-|-|-|-|
| | [Bigoni et al. (2022)](https://doi.org/10.1088%2F1741-2552%2Fac636c) | [GitHub](https://www.github.com/clovbig/MEP_latency) | EMG<25uV pre-TMS<br>10:50ms after TMS<br>differentiate(abs(EMG)) to first peak | first sample of the longest segment with a consecutive sequence of positive derivatives |
| Absolute Hard Threshold Estimator, AHTE | [Šoda et al. (2020)](https://doi.org/10.1109%2FACCESS.2020.3033075) |  |  | first sample in EMG after TMS which is more than 10% of the abs(max(EMG)) away from mean(EMG) minus (arbitrary) 'magic number' | |
| Statistical measures | [Šoda et al. (2020)](https://doi.org/10.1109%2FACCESS.2020.3033075) |  | differentiate(filter(EMG)) | first sample in EMG after TMS above threshold*SD |
| Squared Hard Threshold Estimator, SHTE | [Šoda et al. (2020)](https://doi.org/10.1109%2FACCESS.2020.3033075) | | as AHTE, but square the EMG first | |
|  | [Tecuapetla-Trejo et al. (2021)](https://doi.org/10.1007/s11517-021-02315-z) |  |  |  |
|  | [Kindred et al. (2021)](https://doi.org/10.1016/j.neulet.2021.135884) |  |  |  |
| SignalHunter | [Souza et al. (2018)](https://doi.org/10.5281/zenodo.1326308) | find_latency.m | differentiate(moving average filter(EMG)) | first sample >threshold.*SD minus (arbitrary) 'magic number' |
|  | [Sollmann et al. (2017)](https://doi.org/10.1186/s12868-016-0321-4) |  |  |  |
|  | Huang G and Mouraux A 2015 | | | Statistical measure, using 5SD threshold |
| | [Rábago et al. (2009)](https://doi.org/10.1016/j.clinph.2009.04.020) |  |  |  |