Likely one of the most important - or at least the first - things you do in a TMS experiment is measure the head of your participant.

Good head measurements will substantially decrease the variability of your work, particularly the placement of the TMS coil, [motor thresholds](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Thresholds), and [MEP amplitudes](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEPs). Neuronavigation is not an <em>alternative</em> to or replacement for head measurement - good measurements should be done in every experiment and can help minimise neuronavigation errors.

The measurement system is based on the [10-10 (or 10-20) system](https://en.wikipedia.org/wiki/10%E2%80%9320_system_(EEG)) of head measurements developed by [Jasper (1958)](https://doi.org/10.1016/0013-4694(58)90053-1).

The 10-10 system divides the two axes of the head surface (front-to-back, from nasion to inion; left-to-right, from ear-to-ear) into 10 segments each being 10% of the distance between the two landmarks.

Learning how to find these landmarks and measure in straight lines between them should not be taken for granted. It takes some skill & students need to be supervised while learning to measure the head.

## Head measurement tips
* Remove bands, clips, & earrings - anything that might get in the way
* Place a tight-fitting cap (eg swimming cap) on the head to stop the hair moving around. Roll-up the edges of the cap for smaller heads
* Do not cover the ears with the cap - you need to see them to measure the head
* Measure the head before placing any electrodes or other things on the head
* Learn [how to use a tape measure correctly](https://www.wikihow.com/Read-a-Measuring-Tape) (trainee researchers often do this wrong, adding ~1-2cm error to every measurement)
  * place the distant corner (usually covered in metal) on the same side as the centimetre scale on the start point
  * if the start or end point is a marker or sticker, measure from the very centre of the marker, not from one of its edges
  * stretch the tape tightly in a straight line to the end point
  * pass the tape straight through any landmarks that you need to (eg, the vertex)

## Head measurement posters for your lab
These posters provide an approximate guide to measuring the head in order to find the hand area of M1 (typically 5cm lateral and 1cm anterior to the vertex, Cz(±5,+1)cm).

The 10-20 system is [illustrated here](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Docs/TMSMultiLab_10-20_system.pdf).

Here is a [conversion table](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Docs/TMSMultiLab_10-20_distance_conversion.pdf) to assist in head measurements.

Four-page [poster showing head measurement](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Docs/TMSMultiLab_Head_measurement.pdf) (and the [original file](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Docs/TMSMultiLab_Head_measurement.odg) for editing).

## Expected head & body sizes
In a mostly-white, Western-European sample (N=286), the average head size is 36.5cm from nasion-inion (SD=1.9cm; range 31-42cm), and 36.4cm from ear-to-ear (SD=1.5cm; range 33-40cm). The range and SD of the nasion-inion measurement is higher - the inion is hard to find, and experimenters need to be trained to measure these landmarks reliably.

The data and code to reproduce the following plots is in the [BioMetrics folder](https://github.com/TMSMultiLab/TMSMultiLab/tree/main/BioMetrics).

The distributions are as follows:

![Distribution of head measurements, from nasion-inion and between the pre-auricular points. The means are both around 36.5cm.](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/BioMetrics/data/HandLab_TMSBioMetrics_Distributions.png)

The correlation between head and body measurements is:

![Correlation between nasion-inion distance and the distance between the pre-auricular points - strong correlation with r~0.6](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/BioMetrics/data/HandLab_TMSBioMetrics_Correlations.png)

Data for head measurements are here (see also [primary motor cortex](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Primary-motor-cortex)):

![Distribution of locations of hand and arm muscles in M1, relative to the vertex.](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/BioMetrics/data/HandLab_TMSSites_M1.png)

