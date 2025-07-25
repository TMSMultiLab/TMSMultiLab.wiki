When recording motor evoked potentials (MEPs), the level of background activity in the period before TMS can influence the MEP amplitude. Pre-contracting a muscle during a task increases the amplitude of MEPs. But what about other manipulations, and what are the details of these effects? Is there such a thing as a true "resting" motor threshold?

## Why might background EMG levels matter?
- Replication & consistency - can EMG background explain some differences?
- Multi-centre trials - can we account for differences between sites?
- Biomarkers - are any EMG biomarkers affected by lurking variable differences?
- Also: can we quantify or describe when there _isn't_ a problem with background EMG levels or other assumptions

## Example: people with ALS
- can some between-person differences in EMG levels explain differences in other TMS protocols applied to these people?

## What can you do with different EMG background levels?
- Look for peaks exceeding a specific peak-to-peak amplitude (e.g. >50uV) within a particular time-window
- Use RMS amplitude over a particular time-window (e.g., 200ms before TMS)
- Do nothing / account for it later
- Eyeballing / some other approach

## Retrospective study of baseline EMG levels
- N=45 datasets with 1761 datapoints (each with baseline EMG RMS, MEP and TMS intensity)
- median ~30 trials per person
- used a cut-off of <10uV baseline EMG RMS
- looked at effect of variations in background within this level
- with RMS around 1uV, little effect on MEP probability (around 50% threshold)
- with RMS increasing up to 10uV, MEP probability increases to 75%
- 35 people with ALS, 1238 datapoints - effect replicates (despite greater background RMS in this group)

## Measuring RMS background levels
- check amplification and filtering settings carefully
- remove any DC offset before checking RMS levels (mean of raw EMG baseline should = 0uV)

## What should we do?
- Account for the background EMG variations (at least measure it, perhaps model it)
- Report it and what was done
- Be realistic - some participants or recordings will not meet the lowest numbers like 2uV