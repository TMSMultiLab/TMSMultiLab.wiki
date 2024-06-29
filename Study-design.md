## Guidance
12 recommendations for study design are provided by [Bergmann & Hartwigsen (2021)](https://doi.org/10.1162/jocn_a_01591)

## TMS protocols
Many TMS protocols are available. Some general classifications are given here:

| Protocol | Description |
| --- | --- |
| On-line | TMS while your primary data are collected / while the task is performed |
| Off-line | TMS before and/or after your primary data are collected / not while the task is performed |
| Single-pulse | TMS with one pulse at a time, typically with more than 5 seconds between pulses |
| Thresholding | Usually single-pulse TMS at a range of intensities to find the lowest effective intensity to produce a specific effect (e.g. a particular MEP amplitude) |
| Mapping | Usually single-pulse TMS at a single intensity to find the optimal location to induce a specific effect (e.g., an MEP) |
| Afferent conditioning | One or more electrical or magnetic stimuli are given to a peripheral nerve or skin location at one or more time intervals before a TMS over the motor cortex. Protocols include short- and long-latency afferent inhibition and facilitation (S/LAI/F) |
| Paired- / dual-pulse | TMS with two pulses, usually with the same, short, time interval between pulses (usually <1000ms) |
| Twin-coil | A form of paired- / dual-pulse TMS when the two pulses are delivered from different coils |
| Triple- / Quadruple-pulse | Like paired- / dual-pulse, but three or four pulses from one or more coils |
| Repetitive | TMS is delivered in sequences of (e.g.) five or more pulses at a fixed intensity and frequency |
| Patterned | TMS is delivered in sequences of (e.g.) five or more pulses but the frequency, interval between pulses and intensity may vary |
| Theta-burst | A form of patterned TMS in which bursts of triple-pulse TMS at 50Hz are separated by a gap of 150ms, giving 15 pulses per second. Variations exist. |
| Plasticity | A number of protocols may lead to different kinds of short-term changes in the brain. Some of these have been called 'inhibitory' and others 'facilitatory' protocols, but experimental and participant factors may be important. |

## Non-invasive brain stimulation schema
The [NIBS-BIDS](https://github.com/GiacomoBert/NIBS-BIDS) extension project has devised a three-dimensional description of non-invasive brain stimulation studies:
1. Online vs. Offline
2. Continuous vs. Task-based
3. Behaviour-only vs. Neuroimaging only vs. Behaviour+Neuroimaging

## Safety & ethics
Your TMS protocol and local ethical approval may specify limits on the number, intensity and frequency of pulses that you can apply. See [Ethics & Safety](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Ethics-&-Safety).

## Trials, blocks & sessions
Depends massively on your research question(!), however, some suggestions:

### Online
Single pulse TMS: 30-60 trials per block; 6-60 blocks per session (max: 1800 pulses/day).

Rapid repetitive pulse TMS: 5 pulses per trial at 10-20Hz; 12-60 trials per block; 6-30 blocks per session (max: 1800 pulses/day).

### Offline
Slow repetitive pulse TMS: 10-30 minutes of stimulation at 1Hz, followed by an experimental task; 1-3 blocks per session (max: 1800 pulses/day).

Rapid repetitive pulse TMS (including theta-burst TMS): Small numbers of trials composed of high numbers of TMS pulses over a short time. Refer carefully to [Ethics & Safety](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Ethics-&-Safety) guidance.

### How many TMS pulses for MEP measures?
[Amman et al. 2020](https://doi.org/10.1038/s41598-020-77383-6) - it depends on many factors. present a statistical framework for making decisions; experiment with 100 trials in N=20 participants. Mathematical analysis shows that a number of previous papers (see below) do not provide a useful criterion (because of circularity).

[Schmidt et al. 2009](https://doi.org/10.1016/j.clinph.2009.02.164) - the first ~20 trials tend to have larger MEPs (so, discard the first 20?)

[Bastani & Jaberzadeh 2012](https://doi.org/10.1371/journal.pone.0047582) - ICC; at least 10 (of 15 trials)

[Hashemirad et al. 2017](https://doi.org/10.15412/J.BCN.03080106) - ICC, removing first 3-5 trials

A number of papers have used an analysis method in which the 95% confidence interval of the whole sample (of trials per participant) was used to determine what number of trials is sufficient. This is circular because the analysis tells us only how many datapoints are required until the data look like all of the data. This only tells us about the exact data sampled in each participant, rather than allowing generalisations beyond any individual set of trials. Amman et al. (2020) showed that these results are a product of statistical theory, not of MEP data. These flawed studies include:

[Cuypers et al. 2014](https://doi.org/10.1371/journal.pone.0086380) - at least 30 (of 40 trials)

[Chang et al. 2016](https://doi.org/10.1016/j.clinph.2016.04.001) - 21 to 25 (of 30 trials)

[Goldsworthy et al. 2016](https://doi.org/10.1016/j.neuroscience.2016.02.012) - 20 to 30 (of 40 trials)

[Bashir et al. 2017](https://doi.org/10.3389/fnhum.2017.00121) - 31 to 34 (of 40 trials)

[Biabani et al. 2018](https://doi.org/10.1016/j.neulet.2018.03.026) - 20 to 30 (of 35 trials)


## Power & sample size
Depends entirely on your research question! Power and sample size are directly related to the effect-size that you are studying. Effect-sizes can be increased (and sample-sizes decreased) by decreasing the variability (standard deviation) of your measures both within- and between-participants.

Search for high-quality [meta-analyses](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Meta-analysis) on your research topic, then use statistical power calculators such as [G-Power](https://en.wikipedia.org/wiki/G*Power) or [Power and Sample Size .com](https://powerandsamplesize.com/)

## Confounds
### Auditory
TMS can produce loud impulse noises, as high as ~140dB, depending on distance from the ears - [example data](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Ethics-%26-Safety/TMSMultiLab_TMS_noise_levels.png).

### Somatosensory
TMS on most parts of the head and body can induce cutaneous and deep sensation in the tissue and stimulate nearby nerves, skeletal muscle and smooth muscle.

### Visual
TMS near occipital cortex or retina can induce phosphenes.

### Choosing control sites
TMS stimulates muscles, nerves and other excitable tissue. It also makes a noise. These undesirable side-effects change systematically with the position of TMS on the head. These side-effects may explain around 40-50% of variance in behavioural measures ([Meteyard & Holmes 2018](https://doi.org/10.1016/j.jneumeth.2018.02.008); [Holmes & Meteyard 2018](https://doi.org/10.3389/fpsyg.2018.01989)). The TMS-SMART dataset and webpage may help you select control sites with similar levels of side-effects:

<img src="https://tms-smart.info/images/tms-smart-compass-all-250px.png" alt="alt text" width="50px"> [TMS-SMART](https://tms-smart.info)

A questionnaire was developed by the IFCN to assess some aspects of these side-effects: [Giustiniani et al 2022](https://doi.org/10.1016/j.clinph.2022.06.008)