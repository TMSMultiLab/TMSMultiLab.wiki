# BioMetric variables in TMS

People are different shapes and sizes. Between-person variation in height will likely explain a very high proportion of variance in, for example, MEP latency and MEP amplitude (because taller people have larger muscles, longer nerves, and nerve conduction velocity is relatively constant across healthy people). If the nerves and brain degenerate, so will the relationships between body size and TMS parameters.

This section of the wiki summarises relationships between the body and the brain in TMS studies.

## Motor-evoked potentials

(data and code to follow...)


## Peripheral nerve stimulation
Following electrical stimulation of a peripheral nerve (or skin), somatosensory evoked potentials (SEPs) can be measured at all levels of the nervous system, from the peripheral nerve up to the spine, brainstem, somatosensory cortex and beyond.

### N20
Perhaps the most-used SEP in TMS is the N20 potential, named after the time in ms that the somatosensory cortex begins to process signals arriving after a strong electrical stimulus applied, typically, to the median nerve at the wrist.

Many hundreds or thousands of studies have used the N20 potential to guide the timing of TMS pulses to the brain. For example, the [short-and long-latency afferent inhibition](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Afferent-conditioning) (SAI, LAI) and paired associate stimulation (PAS) [protocols](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Protocols) rely on accurate N20 timing.

The latency of the N20 potential is closely related to a participant's arm length, shoulder-width, height, sex, & age. [Allison et al. 1983](https://doi.org/10.1016/0013-4694(83)90272-9) measured up to 12 different SEP components in 286 participants, and reported regression equations linking sex, age, and height to the expected latencies. For N20, they used the following equations:

Males: <code>N20 Latency (ms) = 0.0444\*AGE(years) + 0.0542\*HEIGHT(cm) + 8.541</code>

Females: <code>N20 Latency (ms) = 0.0314\*AGE(years) + 0.0633\*HEIGHT(cm) + 7.012</code>

Children (under 18 years): <code>N20 Latency (ms) = 0.2571\*AGE(years) + 14.50</code>

Data extracted from Allison et al. (1983), Figure 4, 5, and 6, and code to analyse it are in the [BioMetrics folder](https://github.com/TMSMultiLab/TMSMultiLab/tree/main/BioMetrics). The Figure below shows data separated by male and female participants (but with children and adults pooled together, unlike in the original paper). Log(age) leads to better linear fits (higher R<sup>2</sup>) of latency versus age for 21 out of 22 plots examined. Better fits will (almost certainly) result from including arm length, height, log(age), & sex as predictors.

![](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/BioMetrics/data/allison-t_1983-N20.png)
_Figure 1. Correlations between N20 latency and age, for males (top, blue) and females (bottom, red) separately, and with linear age (bottom) and log(age) (top) as a linear predictor. 21/22 fits examined were better with log(age) on the x-axis._

From the published data, 17 unique individuals could be identified - correlations between the variables for these 17 people are illustrated here:

![](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/BioMetrics/data/allison-t_1983_correls.png)
_Figure 2. Correlations between height and five SEP component latencies, for 17 distinct individuals identified from the full dataset of N=286. Each graph shows component latency in ms on the x-axis, and height in cm (top row) or latency in ms on the y-axis. Males and females have not been separated. All variables are highly correlated with each other. Correlations improve once arm (proportionally longer in males) and shoulders (proportionally wider in males) are no longer relevant - ie, for all potentials later than N10 (Erb's point)._
