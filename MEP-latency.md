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

| Method<br>Citation/Links | TMSMultiLab Versions | Sample | Filtering | Windows | Detection principles | Notes |
|-|-|-|-|-|-|-|
| Derivative ratio<br><br>[Boyles et al. 2026](https://doi.org/10.1038/s41598-026-61560-0)<br><br>[Code](https://doi.org/10.5281/zenodo.16966802) | [MatLab](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Analysis/Matlab/MEP_onset_Boyles_2026.m) | N=3; FDI, APB, ADM, EDC, FDS, BB, TB, AD | 10-1000Hz; 2kHz | -250:500ms; -100:-1ms; 5:45ms | 1st sample w large ratio of pre:post sample slopes | 14 parameters; 3x human raters |
| FeatX<br><br>[Nguyen et al. 2025](https://doi.org/10.3389/fnins.2024.1415257)<br><br>[Code](https://github.com/NeuromodulationUEF/MEPFeatX); [Data](https://zenodo.org/records/8194967) | | | | | | |
| DELMEP<br><br>[Milardovich et al. 2023](https://doi.org/10.1038/s41598-023-34801-9)<br><br>[Code](https://github.com/connect2brain/delmep) |  |  | <15uV pre; 9ms moving average; rectified; amp-normalised | 10:50ms | deep learning perceptron network |
| [Bigoni et al. (2022)](https://doi.org/10.1088%2F1741-2552%2Fac636c)<br><br>[Code](https://www.github.com/clovbig/MEP_latency) |  |  | <25uV; diff(abs(EMG)) to 1st peak | 10:50ms | 1st sample of longest segment w. consec sequence of +ve derivs |
|  [Tecuapetla-Trejo et al. (2021)](https://doi.org/10.1007/s11517-021-02315-z) |  |  |  |  |  |  |
|  [Kindred et al. (2021)](https://doi.org/10.1016/j.neulet.2021.135884) |  |  |  |  |  |  |
| Absolute Hard Threshold Estimator, AHTE<br><br>[Šoda et al. (2020)](https://doi.org/10.1109%2FACCESS.2020.3033075) |  |  |  |  | 1st sample >10% of abs(max(EMG)) away from mean(EMG); minus (arbitrary) 'magic number' | |
| Squared Hard Threshold Estimator, SHTE<br><br>[Šoda et al. (2020)](https://doi.org/10.1109%2FACCESS.2020.3033075) |  |  |  |  | as AHTE, but square EMG first | |
| Statistical measures<br><br>[Šoda et al. (2020)](https://doi.org/10.1109%2FACCESS.2020.3033075) |  |  | diff(filt(EMG)) |  | 1st sample above M + N*SD |
| SignalHunter<br><br>[Souza et al. (2018)](https://doi.org/10.5281/zenodo.1326308) |  |  | diff(moving avg filt(EMG)) |  | 1st sample > M + N.*SD minus (arbitrary) 'magic number' | |
| [Sollmann et al. (2017)](https://doi.org/10.1186/s12868-016-0321-4) |  |  |  |  |  |  |
| Huang G and Mouraux A 2015 |  |  |  |  | Statistical measure, using 5SD threshold |  |
| [Rábago et al. (2009)](https://doi.org/10.1016/j.clinph.2009.04.020) |  |  |  |  |  |  |
| CUSUM | [MatLab](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Analysis/Matlab/MEP_onset_cusum.m) | | | | integrates EMG over  detection window, finds 1st sample > baseline M+N*SD | see eg [Ellaway 1978](https://doi.org/10.1016/0013-4694(78)90017-2), [Davey et al. 1986](https://doi.org/10.1016/0165-0270(86)90068-3), [King et al. 2006](https://doi.org/10.1016/j.jneumeth.2005.06.007) |