When designing TMS experiments, researchers often choose to use discrete levels of stimulus parameters, present multiple repetitions of those parameters within the experiment, average across repetitions per condition and subject, then perform some sort of group-level analysis (t-test, ANOVA, correlation, etc).

This is likely a statistically sub-optimal approach when the underlying variables being studied are **continuous** rather than **discrete**.

## Continuous variables
Typical continuous variables in TMS research include:
* TMS intensity (eg for recruitment curves)
* TMS latency (eg for single- or paired-pulse protocols)

## Discrete designs
Discrete experimental designs include:
* Recruitment curves with several values of TMS intensity (eg, 100%, 120%, 140% MSO)
* Paired-pulse experiments with several values for inter-pulse latency (SICI/ICF: 1,2,5,10,15,20; SAI: N20+2, N20+4, N20+12ms)

Good reasons to use a discrete design may include if it is really not possible to randomise and/or present the stimuli (ie, TMS intensity or time) as continuously as you wish. For example: if you can't control the TMS parameters (eg %MSO) with a cable / automatically.

## Continuous designs
A statistically more powerful approach is to study the full range of the continuous variable and not to 'clump' together levels of the independent variable.

Assuming that the variable really is truly continuous (this is likely true for %, ms), then, on average, continuous sampling will give larger r^2 values (or t-test scores) and smaller p-values for the same data - so, greater power.

## Simulation
A simulation was performed in Matlab. The code is here. The output is below...

Methods: 20 datapoints sampled along the full range