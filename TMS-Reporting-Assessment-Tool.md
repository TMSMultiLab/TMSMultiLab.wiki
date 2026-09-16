This page details notes and discussion on the development and testing of [a new TMS reporting checklist](https://tms-rat.org/) by [Székely et al. 2026](https://doi.org/10.1016/j.brs.2026.103155). For full details, please see the [TMS-RAT website](https://tms-rat.org/) and the dedicated [TMS-RAT repository](https://github.com/TMSMultiLab/TMS-RAT) and [wiki]().

**NOTE: These pages are under development and are not 'publication-ready'.**


## Feedback from [Meeting #9](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Meetings#past-meetings) in September 2025

(Anonymised transcript of discussion, with post-discussion responses)

We will use the RAT in the lab, but have some concerns:

Q: items have been labelled as 'required' or 'not required' - this is a problem because some times an item is only really relevant for one specific protocol or measurement. An example is height: this may be useful for MEP latency, but not for many other protocols.

A: Agree that this is a diffiult item. First, height is also useful for (eg), somatosensory evoked potentials, paired-associate stimulation (PAS) protocols, and afferent inhibition protocols, also for triple stimulation technique, and really in any protocol where communication between the brain and body is involved (because people's bodies are different sizes). Height in combiation with weight (eg BMI) may also be useful in MEP amplitude (though this may be better measured as subcutaneous fat thicknesses)

Q: If we don't think something should be reported, we would be losing points in the tool when we don't report it.

A: Agree that not every item in every section will be needed for every protocol or report. To develop the tool we divided everything into Sections to encourage a modular approach. Ideally, each Section will be used independendently, flexibly combined with other sections for each protocol. But, a systematic reviewer may decide that one item really is not relevant. They could attempt to use the complete tool, then re-calculate their ratings at the end, using fewer than all of the original items (indeed, researchers are doing this with the Chipchase checklist already).

Q: What can we report in the paper to get around choosing not to report an item?

A: We would recommend saying something like: 'We followed the TMS-RAT v1.0 sections A-F, H, I and J, but did not include item A4 (Height) as there was no reason to record this measurement.' This should be sufficient reporting that allows the reader to decide.

Q: How is 'Full' vs 'Part' vs 'Missing' defined in the tool - what counts?

A: This has been extensively revised throughout the development of the tool. For quantitative items, Full reporting requires a measure of central tendency (mean or median) AND a measure of dispersion (SD or SE). For other items, please check the detailed guidance. One general point is that wherever an item could be divided into two disctinct but related aspects (e.g., stimulus waveform and duration), Full reporting requires both, while Partial reporting is for when only one aspect is given.

Q: Meta-analysis and mega-analysis of raw data could bypass a lot of reporting requirements - eg if the parameters are all in the data

A: Agree - sharing of raw data and meta-data in a standard format (e.g., NIBS-BIDS) would allow a methods report to be generated semi-automatically. We will be immplementing a Methods-Generator on the TMS-RAT website

Q: Will there be a preprint version?

A: Yes! hopefully in the next month or two

Q: What are the ways to make sure the tool is most usable or widely used?

A:
- Include as part of a preregistration template
- Try to get listed with editorial guidelines at journals (Brain Stimulation, Clinical Neurophysiology, TMS, Cortex, ExpBrainRes, ????)
- May need to use personal contacts to get editors to sign-up, to list the advice on their guidelines for authors
- Create a methods generator on the TMS-RAT website
- Encourage users and authors to use their local connections and to suggest others
- Reachi people via conferences & workshops
- Advertise where possible
- Youtube / BlueSku / Social media
- Need to provide an easy introductory guide (materials, instructions, multimedia) to lead people in - the website and googlesheets are intimidating!
- Need to convince people to make the effort to start using the RAT rather than not

Other points raised

- Should be clear that everything should go into the Methods section, ideally similarly-formatted, so that reports are easier to read (and rate)
- Some items are 'Results' and some are 'Methods' (e.g., MEP amplitude is a Result)
- The TMS-RAT could be used as a researcher training tool, part of all TMS training
- Could also be part of critical thinking / crticial analysis seminars or courses in MSc or PhD training


## Issues remaining / development
* Wording of criteria need updating, tightening-up
* In multi-experiment and/or multi-group studies, does the checklist apply to the experiment, group, or the whole article?
* If a study only uses motor cortex stimulation to obtain a threshold, do they need to report all items in Section C?
* Need examples of reporting at all levels
* Need templates (eg Excel, html, json) for ratings in meta-analysis
* Need templates for _generating methods sections_ (eg, like FSL fMRI software)
* Need to align with NIBS-BIDS (and perhaps Big-TMS Data)
* Need to discuss or link to Risk of Bias, and other Quality aspects
