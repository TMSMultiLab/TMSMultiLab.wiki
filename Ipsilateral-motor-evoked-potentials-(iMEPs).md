Under certain conditions, MEPs may be produced by TMS applied over the ipsilateral motor cortex. Typically, this requires high TMS intensity (eg, 200% RMT or 100% MSO), and voluntary activation of the muscle. See also [ipsilateral silent periods, (iSP)](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Silent-periods) and [Inter-hemispheric-Inhibition (IHI)](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Inter-hemispheric-inhibition-(IHI)).

It is not known where in the brain iMEPs are generated. Alternative hypotheses are:

* neural connections to the opposite hemisphere (transcallosal)
* ipsilateral motor pathways (eg cortico-rubrospinal or cortico-propriospinal)
* spread of current to the opposite hemisphere (ie, they are not 'ipsilateral')

## Measuring iMEPs
Various methods are available for detecting iMEPs from the EMG signal (which is typically a noisy one, given the ongoing muscle contractions). The best-available summary and evaluation of these methods was provided by [Guggenberger et al (2022)](https://doi.org/10.1088/1741-2552/ac6dc4). These authors used a grand-average MEP template derived from a principal components analysis of 2450 MEPs from 55 participants. They also compared 11 other iMEP algorithms and evaluated them according to their strictness and reliability.

This paper comes with an [open dataset](https://doi.org/10.5281/zenodo.5266491.), and code for the [DIMEP toolbox on github](https://github.com/agricolab/tool-dimep).

See also [Mohan et al. 2025](https://doi.org/10.1088/1741-2552/ada827)