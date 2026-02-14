This page details past work on [TMS reporting quality assessments](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Reporting). All the data here are from meta-analyses which have used the [Chipchase et al. (2012)](https://doi.org/10.1016/j.clinph.2012.05.003) reporting checklist to assess the studies included in their meta-analysis. Some of these meta-analyses have added questions and operational definitions to the Checklist.

The data and figures come from .csv files and matlab code in the the [Reporting folder](https://github.com/TMSMultiLab/TMSMultiLab/tree/main/Reporting).

TMSMultiLab has developed a new [TMS-Reporting-Assessment-Tool](https://github.com/TMSMultiLab/TMSMultiLab/wiki/TMS-Reporting-Assessment-Tool), for more details see the [TMS-RAT website](https://tms-rat.org).

## TMS reporting over time
![](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Reporting/Chipchase_study_reporting.png)
_The proportion of Checklist criteria Reported (in red), or Controlled (in blue), by 681 TMS studies, according to Chipchase's (2012) checklist. Year is on the x-axis of all panels, and the proportion of criteria that each study meets is on all y-axes. The top two panels show all individual studies (dots) with a best-fit linear regression (solid line), 95% confidence interval (broken lines), and R<sup>2</sup>. The lower two panels show the means (squares) and 95% confidence intervals (vertical lines) for data across articles published in each year._

## TMS reporting per Checklist item
![](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Reporting/Chipchase_item_reporting.png)
_The proportion of 681 TMS studies which Report (in red), or Control (in blue) each of the 30 items of Chipchase's (2012) checklist separately. Item number (1-30) is on the x-axis. Data shows the mean (circle) and the bootstrapped 95% confidence intervals (vertical lines) across all studies. Items 1-8 are for Participant factors; 9-25 are Method factors; 26-28 apply to Paired-pulse TMS studies only; 29-30 are Analysis factors._

## TMS reporting in different journals
![](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Reporting/Chipchase_study_reporting_journals.png)
_The proportion of criteria reported, for 126 TMS studies across the four most-commonly assessed journals (plus 'Other' articles not (yet) published in journals. There are no clear differences between journals, even for the journal that published the Chipchase et al. (2012) checklist (Clinical Neurophysiology)._

![](https://github.com/TMSMultiLab/TMSMultiLab/blob/main/Reporting/Chipchase_study_reporting_journal_means.png)
_The mean proportions of criteria reported, for the 25 most-commonly assessed journals (plus 'Other' articles not (yet) published in journals. Data are mean (filled circles) and 95% confidence intervals (lines)._

## Checklist items

### Key to tables
Which checklist items are used in different articles is indicated with these codes:
* C: from [Chipchase et al. (2012)](https://doi.org/10.1016/j.clinph.2012.05.003) (Delphi process)
* P: from [Pellegrini et al. 2020]()
* R: from [Rohel et al. 2021](https://doi.org/10.1002/ejp.1746)
* G: from [Gefferie et al. 2023](https://doi.org/10.1002/hbm.26260)

Operational definitions were first taken from [Rohel et al. (2021)](https://doi.org/10.1002/ejp.1746) and are abbreviated in these tables. 

Inter-rater reliabilities are taken from Rohel et al. (2021), who reported Gwet's AC1 across 40 studies. [Desmons et al (2023)](https://doi.org/10.3389/fnins.2023.1180816) also reported AC1, but only to 1 decimal place, so the values are not as precise.

**N/A** = not applicable

**NSD** = not significantly different

**\-** = not assessed or no data

The percentages of studies Reporting and Controlling come from a meta-review of 32 meta-analyses reporting 681 studies. See the [Reporting folder](https://github.com/TMSMultiLab/TMSMultiLab/tree/main/Reporting) for the data and matlab analysis code. Numbers are means and {bootstrapped 95% confidence intervals}.

<hr>

## Participants
|Criterion & sources|Operational definition<br>Reported|Operational definition<br>Controlled|%&nbsp;Reported<br>Mean<br>{95%CI}|%&nbsp;Controlled<br>Mean<br>{95%CI}|Inter-rater agreement<br>Gwet's AC1<br>{95%CI}|
|-|-|-|-|-|-|
|**Age**<br><br>C1<br>R1<br>G1|Participant age is reported|If 2+ groups, age has been statistically compared between groups & is not NSD<br><br>N/A if only 1 group|**92.8**<br><br>{90.6,&nbsp;94.9}| **29.3**<br><br>{21.1,&nbsp;38.9}|**0.97**<br><br>{0.92,&nbsp;1.00}|
|**Gender**<br><br>C2<br>R2<br>G2|Participant gender is reported|If 2+ groups, proportion male & female statistically compared between groups (eg, Chi-square test) & is NSD<br><br>N/A if 1 group|**92.4**<br><br>{90,&nbsp;94.6}| **38.2**<br><br>{26.5,&nbsp;50}|**0.92**<br><br>{0.82,&nbsp;1.00}|
|**Handedness**<br><br>C3<br>R3<br>G3|Participant handedness is reported|If 2+ groups, proportion right- & left-handed statistically compared between groups  (eg, Chi-square test) & is NSD<br><br>N/A if 1 group|**52.2**<br><br>{47.8,&nbsp;56.5}| **45**<br><br>{36.4,&nbsp;53.5}|**0.79**<br><br>{0.62,&nbsp;0.95}|
|**Prescribed medication**<br><br>C4<br>G4|||**21.7**<br><br>{17.5,&nbsp;26.1}| **21.1**<br><br>{11.8,&nbsp;30.3}|-|
|**CNS active drugs**<br><br>C5<br>R4b|N/A|Statement that participants with neuroactive drugs are excluded|**38**<br><br>{33.4,&nbsp;42.8}| **19**<br><br>{12.1,&nbsp;25.9}|-|
|**Neurological or psychiatric conditions**<br><br>C6<br>R4a<br>G5|N/A|Statement that participants with neurological conditions are excluded|**51**<br><br>{45.7,&nbsp;56.4}| **35.8**<br><br>{28.4,&nbsp;43.2}|**0.59**<br><br>{0.33,&nbsp;0.86}|
|**Medical conditions**<br><br>C7|||**36.9**<br><br>{32.3,&nbsp;41.6}| **31.2**<br><br>{23.2,&nbsp;39.3}|-|
|**History of specific motor activity**<br><br>C8<br>R5|Proportion of participants with a significant history of repetitive motor activity is reported (eg, musician, athlete, video games, repetitive work)|If 2+ groups, proportion performing repetitive motor activity statistically compared between groups (eg, Chi-square test) & is NSD<br><br>N/A if 1 group|**31.3**<br><br>{27,&nbsp;35.7}| **3.1**<br><br>{0.775,&nbsp;6.2}|**0.97**<br><br>{0.92,&nbsp;1.00}|

## Methods
|Criterion & sources|Operational definition<br>Reported|Operational definition<br>Controlled|Reported<br>%|Controlled<br>%|Inter-rater agreement<br>Gwet's AC1<br>{95%CI}|
|-|-|-|-|-|-|
|**Position & contact of EMG electrode**<br><br>C9<br>R6|Preparation & procedure of EMG electrode placement is described with sufficient detail to allow replication. For intrinsic hand muscle, statement that electrodes placed in belly-tendon or belly-belly configuration is sufficient. For other muscles, exact configuration required. Citation of recognised standards is sufficient|Citations provided to justify EMG preparation methods (SENIAM, ISEK, etc)|**73.6**<br><br>{69.6,&nbsp;77.3}| **38.6**<br><br>{31.3,&nbsp;45.8}|**0.83**<br><br>{0.68,&nbsp;0.98}|
|**Contraction level of target muscles**<br><br>C10<br>R7|For experiments performed at rest, method reported for ensuring the participant is relaxed (eg, visual EMG inspection, online EMG feedback). For experiments performed during voluntary contraction, target EMG level (eg, %MVC) is described and feedback given to allow the participant to achieve the target contraction level|Level of EMG activity immediately before TMS (eg, RMS value) statistically compared between conditions and is not significantly different|**71.2**<br><br>{67.3,&nbsp;74.9}| **34**<br><br>{26.9,&nbsp;41.3}|**0.55**<br><br>{0.33,&nbsp;0.78}|
|**Prior motor activity of target muscles**<br><br>C11<br>R8|N/A|Level of motor activities performed between trials (eg, during breaks in the experiments) is controlled. Includes at least instructions about the level of activity wanted (most of the time "stay relaxed") during the experiment. For experiments including the evaluation of both active and resting MEPs, the interval between and/or the order of the conditions should be reported and justified to avoid contamination of resting MEPs by prior active contraction|**28.3**<br><br>{24,&nbsp;32.7}| **28.9**<br><br>{22.3,&nbsp;36.1}|**0.45**<br><br>{0.14,&nbsp;0.76}|
|**Contraction level of non-target muscles**<br><br>C12<br>R9|N/A|The process of excluding trials based on the level of relaxation / contraction of other muscles is reported and sound. For instance, visual inspection of pre-stimulus EMG in muscles other than those being tested|**21.8**<br><br>{17.4,&nbsp;26.2}| **10.9**<br><br>{6.67,&nbsp;15.8}|**0.87**<br><br>{0.74,&nbsp;1.00}|
|**Coil type (size & geometry)**<br><br>C13a<br>R10<br>G15|Coil geometry reported in sufficient detail to allow replication|N/A unless study performed in multiple centers or with multiple coils, then: same coil type used for all participants|**87.7**<br><br>{84.8,&nbsp;90.4}| **58.5**<br><br>{49.1,&nbsp;67.9}|**0.84**<br><br>{0.71,&nbsp;0.98}|
|**Coil orientation**<br><br>C14<br>R11a<br>G17|Coil orientation reported with sufficient detail to allow replication|Use of neuronavigation system to control coil orientation|**64**<br><br>{59.1,&nbsp;68.9}| **27.1**<br><br>{19.1,&nbsp;35.5}|**0.73**<br><br>{0.55,&nbsp;0.91}|
|**Direction of induced current**<br><br>C15<br>R11b<br>G19|Direction of induced current in brain reported with sufficient detail to allow replication|Use of neuronavigation system to control coil orientation|**42.1**<br><br>{37.8,&nbsp;46.4}| **19.7**<br><br>{13.4,&nbsp;26.8}|-|
|**Coil location**<br><br>C16a<br>R12a<br>G18|A sound method for ensuring coil location has been used with or without the use of a neuronavigation system. For instance, marking the stimulation location on subjects scalp is sufficient|Use of neuronavigation system to control coil location|**64.6**<br><br>{60.6,&nbsp;68.6}| **40.7**<br><br>{33.5,&nbsp;47.9}|**0.89**<br><br>{0.77,&nbsp;1.00}|
|**Coil stability**<br><br>C16b<br>R12b|Method for ensuring coil stability used with or without neuronavigation system. Marking the stimulation location on scalp is sufficient|Use of neuronavigation system to control coil stability|**64.6**<br><br>{60.6,&nbsp;68.6}| **40.7**<br><br>{33.5,&nbsp;47.9}|-|
|**Stimulator**<br><br>C17<br>R13a<br>G14|Type of stimulator is reported|N/A unless study performed in multiple centers, then: same stimulator type used for all participants|**93.8**<br><br>{91.7,&nbsp;95.7}| **71.4**<br><br>{61.5,&nbsp;80.2}|**0.91**<br><br>{0.81,&nbsp;1.00}|
|**Stimulation intensity**<br><br>C18<br>R14<br>G21|Stimulation intensity reported with sufficient detail to allow replication|Stimulation intensity is determined individually for each participant (eg, based on motor threshold or standardized targeted MEP size)|**87.7**<br><br>{84.7,&nbsp;90.3}| **79.9**<br><br>{73.8,&nbsp;86}|**0.70**<br><br>{0.52,&nbsp;0.89}|
|**Pulse shape**<br><br>C19<br>R13b<br>G24|Pulse shape used is reported|N/A unless study performed in multiple centers, then: same pulse shape used for all participants|**26.1**<br><br>{22.4,&nbsp;30}| **22**<br><br>{14.3,&nbsp;30.8}|-|
|**Determination of optimal hotspot**<br><br>C20<br>R15|Method described with sufficient detail to allow replication, or referenced|Appropriate reference or justification provided to justify method. If 2+ muscles evaluated, hotspot determined individually for each muscle|**67.7**<br><br>{63.6,&nbsp;71.7}| **39.8**<br><br>{32.5,&nbsp;47}|**0.43**<br><br>{0.20,&nbsp;0.66}|
|**Time between MEP trials**<br><br>C21<br>R16<br>G26|Time between MEP trials is reported with sufficient detail to allow replication|Time between MEP trials should vary slightly from one trial to the other in order to prevent anticipation of TMS|**39.4**<br><br>{35.4,&nbsp;43.4}| **43.4**<br><br>{35.5,&nbsp;50.6}|**0.51**<br><br>{0.28,&nbsp;0.74}|
|**Time between days of testing**<br><br>C22<br>R16<br>G13|Time between days of testing reported with sufficient detail to allow replication|If more than one group of participants, time between days of testing should be the same between groups<br><br>N/A if only one group of participants<br><br>N/A if only one day of testing reported and controlled criteria are N/A|**90.9**<br><br>{86.5,&nbsp;94.7}| **60**<br><br>{50.5,&nbsp;69.5}|**0.83**<br><br>{0.69,&nbsp;0.98}|
|**Subject attention (arousal) during testing**<br><br>C23<br>R17|N/A|Sound method to control subjects' attention during, reported with sufficient detail to allow replication. Task controlling attention should be used when testing subjects at rest (eg, counting stimuli, detecting visual stimuli, pain rating after each block). When active TMS is evaluated, the presence of a target contraction to sustain with feedback is sufficient to control subjects' attention|**26.8**<br><br>{22.8,&nbsp;31.1}| **25.6**<br><br>{19.2,&nbsp;32.3}|**0.29**<br><br>{-0.03,&nbsp;0.60}|
|**Method to determine motor threshold**<br><br>C24<br>R19|Statement explaining how motor threshold was determined with sufficient detail to allow replication, or referenced|Appropriate references provided to justify method. If 2+ muscles evaluated, threshold determined individually for each tested muscle|**80.2**<br><br>{76.8,&nbsp;83.5}| **48.2**<br><br>{41,&nbsp;56}|**0.71**<br><br>{0.51,&nbsp;0.90}|
|**Number of MEP measures made**<br><br>C25<br>R20<br>G27|Number of MEP measures in each condition is reported|Number of MEPs included in the analyses and how excluded stimulations were managed is described (eg if X stimulation were not valid, were they retested or excluded from analyses)|**70**<br><br>{66.1,&nbsp;73.7}| **50**<br><br>{42.2,&nbsp;57.2}|**0.60**<br><br>{0.39,&nbsp;0.82}|

## Paired-pulse
|Criterion & sources|Operational definition<br>Reported|Operational definition<br>Controlled|Reported<br>%|Controlled<br>%|Inter-rater agreement<br>Gwet's AC1<br>{95%CI}|
|-|-|-|-|-|-|
|**Paired-pulse: Intensity of test pulse**<br><br>C26|||**92.1**<br><br>{86.1,&nbsp;97}| **78.8**<br><br>{67.3,&nbsp;90.4}|-|
|**Paired-pulse: Intensity of conditioning pulse**<br><br>C27|||**93**<br><br>{88,&nbsp;98}| **80.8**<br><br>{69.2,&nbsp;90.4}|-|
|**Paired-pulse: Inter-stimulus interval**<br><br>C28<br>G25|||**90.5**<br><br>{84.8,&nbsp;95.2}| **73.2**<br><br>{58.5,&nbsp;85.4}|-|

## Analysis
|Criterion & sources|Operational definition<br>Reported|Operational definition<br>Controlled|Reported<br>%|Controlled<br>%|Inter-rater agreement<br>Gwet's AC1<br>{95%CI}|
|-|-|-|-|-|-|
|**Method for determining MEP size during analysis**<br><br>C29<br>R21|Method described with sufficient detail to allow replication|If method is reported it is automatically controlled|**76.4**<br><br>{72.8,&nbsp;79.9}| **72.6**<br><br>{65.3,&nbsp;79}|**0.84**<br><br>{0.68,&nbsp;0.99}|
|**Size of unconditioned MEP**<br><br>C30|||**57.8**<br><br>{52.1,&nbsp;63.1}| **50**<br><br>{37.5,&nbsp;62.5}|-|