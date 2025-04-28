Return to [Projects Page](https://github.com/TMSMultiLab/TMSMultiLab/wiki/TMSMultiLab-Projects)
## Project overview
This project aims to determine data filtering recommendations for accurate MEP quantification. This will be achieved through the creation of realistic simulated MEPs. A data simulation approach is ideal for this task because the 'ground truth' is known, and noise can be added after ground truth quantification, to then test the performance of different filter parameters on measurement accuracy. 

### Real data
* Collect real MEP data across multiple TMSMultiLab sites to determine the shape and frequency profile of real MEPs
* These data will be used to model and simulate a range of realistic MEPs
* Also assess filter performance on real MEP data based on calculating the signal to noise ration (SNR) across different filter parameters

### Simulation of MEPs
* An MEP simulation script has already been developed and presented at TMS@40 
* Based on feedback, the plan is now to change the simulation script in various ways to improve simulation accuracy:
> * Change modelled noise to absolute values instead of relative to MEP amplitude.
> * Ensure simulated MEPs are within realistic frequency range
> * Model monophasic, biphasic, and triphasic responses

## Project Lead
|Name|Institution|
|-|-|
|[Justin Andrushko](https://orcid.org/0000-0003-2258-1689)|[Northumbria University](https://www.northumbria.ac.uk/)|

## Collaborators
If you are interested in collaborating on this project you will be asked to provide anonymized MEP data. These files will need to be in a text file format. The following information will be necessary:
* Sampling rate
* Event markers (i.e., stimulation triggers) need to be clearly defined in the data
* Data acquisition hardware, software, and any analog or digital filter settings will need to be provided.
> * Ideally data provided will not have digital filters applied since this is part of the evaluation process.

|Name|Institution|
|-|-|
|[Friederike Breuer](https://orcid.org/0000-0002-3020-6590)|[Johannes Gutenberg University Mainz] (https://www.tobergmann.de/friederike-breuer/)|
|||

