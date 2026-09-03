Lots of software to design, run, and analyse data from TMS experiments is available. The information here provides an overview, with links to the sources.

## Multi-purpose software
The BEST toolbox allows hardware control, experimental design, and recording of data for TMS and other electrophysiological studies. It also provides some analysis and plotting of data: [BEST, Hassan et al. (2022)](https://doi.org/10.1016/j.brs.2021.11.017) - [github](https://github.com/umair-hassan/best-toolbox/releases).

## Closed-loop control
Closed-loop control aims to reduce the experimenter's input as much as possible while running TMS studies.

| Reference | Tool | Language | Functions |
|-|-|-|-|
| [Boidequin et al., 2026](https://www.biorxiv.org/content/10.64898/2026.03.25.714235v1) | RMT-Finder | Signal | RMT relative frequency |
| [Hassan et al., 2022](https://doi.org/10.1016/j.brs.2021.11.017) | BEST toolbox | Matlab | Multi: Hardware control, thresholds |
| [Kaelin-Lang & Cohen, 2000](https://doi.org/10.1016/S0165-0270(00)00284-3) | | LabView | Multi: Thresholds, curve-fitting |

## Stimulator control

| Method | Toolbox | Function | Language | Hardware | Reference | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Coil positioning | NaviNIBS |  |  | Neuronavigation | [Cline et al. (2025)](https://doi.org/10.1088/1741-2552/adfab2) |  |
| Coil positioning | StimTrack |  | C++ | Optical tracker | [Ambrosini et al. (2018)](https://doi.org/10.1016/j.jneumeth.2017.09.012) |  |
| Stimulator control | MAGIC | BEST | Matlab | Magstim<br>Magventure | [Saatlou et al. (2018)](https://doi.org/10.1016/j.brs.2018.05.015) | [github](https://github.com/nigelrogasch/MAGIC/releases) |
| Stimulator control | Magneto |  | Python | Magstim | [A Hurst, GitHub](https://github.com/a-hurst/magneto) |  |
| Stimulator control | MagPy |  | Python | Magstim | [McNair (2017)](https://doi.org/10.1016/j.jneumeth.2016.11.006) |  |
| Stimulator control |  |  | LabView | Magstim | [Sinclair et al. (2006)](https://doi.org/10.1016/j.jneumeth.2006.05.021) |  |

## Threshold-hunting
| Method | Toolbox | Function | Language | Hardware | Reference | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Threshold-hunting | Stochastic Approximator of Motor Threshold (SAMT) |  |  |  | [Wang et al. (2025)](https://doi.org/10.1101/2025.06.03.25328918) |  |
| Threshold-hunting | TMS motor threshold assessment tool<br>(MTAT 2.1) |  |  |  | [Awiszus & Borckardt (2018)](https://www.clinicalresearcher.org/software.htm) | PEST, MLE |

## Neurophysiology & signal processing

| Method | Toolbox | Function | Language | Hardware | Reference | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Neurophysiology | NeMo-TMS |  | Matlab |  | [Shirinpour et al. (2021)](https://doi.org/10.1016/j.brs.2021.09.004) | [github](https://github.com/OpitzLab/NeMo-TMS) |
| Artefact removal | SARGE |  |  |  | [Erez et al. 2010](https://doi.org/10.1016/j.jneumeth.2010.06.005) | [github](https://github.com/ibglab/SARGE) |

## EMG & MEP analysis

| Method | Toolbox | Function | Language | Hardware | Reference | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| MEP analysis | MEPFeatX | <code>find_latency.m</code><br><code>find_duration.m</code><br><code>find_nPhases.m</code> | Matlab |  | [Nguyen et al., 2025](https://doi.org/10.3389/fnins.2024.1415257) | [github](https://github.com/NeuromodulationUEF/MEPFeatX)<br><br>2 watching, 0 forks |
| MEP analysis | DELMEP |  | Python |   |[Milardovich et al., 2023](https://doi.org/10.1038/s41598-023-34801-9) | [github](https://github.com/connect2brain/delmep)<br><br>8 watching, 7 forks, 8 citations |
| MEP analysis | MEPautomatedanalysis |  | Matlab |  |  | [github](https://github.com/SoniaTurrini/MEPautomatedanalysis)<br><br>1 watching, 0 forks |
| MEP analysis | MEP_Features |  | Matlab |  | [Tecuapetla-Trejo et al. (2021)](https://doi.org/10.1007/s11517-021-02315-z) | Time-frequency analysis<br><br>11 citations |
| MEP analysis | MEP-ART |  | Matlab |  | [Skelly et al., 2020](https://doi.org/10.1016/j.brs.2020.09.012) | [github](https://github.com/Pundik-BPNR-Lab/MEP-ART)<br><br>2 watching, 1 forks, 3 citations |
| MEP analysis | Motometrics |  | Matlab |  | [Giridharan et al., 2019](https://doi.org/10.3389/fninf.2019.00008) | [github](https://github.com/shivak7/Motometrics)<br><br>focus on recruitment curves, 15 citations |
| MEP analysis | SignalHunter |  | Matlab |  | [Souza et al. (2018)](https://doi.org/10.5281/zenodo.1326308) | [github](https://github.com/biomaglab/signalhunter)<br><br>4 watching, 11 forks, 4 citations |
| MEP analysis | APP |  | Mathcad 14 |  | [Rábago et al. (2009)](https://doi.org/10.1016/j.clinph.2009.04.020) | 35 citations |
| MEP analysis | MEP Analysis | | Python | | | [github](https://github.com/nicolasmcnair/MEPAnalysis)<br><br>1 watching, 1 fork |
| EMG recording & analysis | VETA |  | Matlab |  | [Jackson & Greenhouse, 2019](https://doi.org/10.3389/fnins.2019.00975) | [github](https://github.com/greenhouselab/Veta/tree/master)<br><br>0 watching, 2 forks, 23 citations |
| EMG & MEP analysis | TMS Analysis ToolBox |  | Matlab |   | | [github](https://github.com/CunninghamLab/TMSAnalysisToolBox)<br><br>6 watching, 4 forks |
| EMG & MEP analysis | MEP CMAP Analyser|  | Python & Rust |   | | [github](https://github.com/jandrushko/mep-cmap-analyser)<br><br>0 watching, 0 forks |
| EMG & MEP analysis | MAVIN |  |  |  | [Mullins and Hanlon, 2016](https://doi.org/10.1016/j.brs.2015.11.009) | 8 citations |
| EMG & MEP analysis | CortExTool |  | Matlab |  | [Harquel et al., 2016](https://hal.archives-ouvertes.fr/hal-01390016) | 12 citations |
| EMG & MEP analysis | HandLabToolBox | <code>hl_emg_filter.m</code><br><code>hl_mep.m</code> | Matlab |  |  | [github](https://github.com/TheHandLab/HandLabToolBox)<br><br>3 watching, 0 forks |
| EMG analysis | BioSspy | | | | [Abbink et al. 1998](https://doi.org/10.1046/j.1365-2842.1998.00242.x) | [BioSspy](https://biosppy.readthedocs.io/en/stable/biosppy.signals.html#biosppy-signals-emg) |

## TMS-EEG

| Method | Toolbox | Function | Language | Hardware | Reference | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TMS-EEG | TESA |  |  |  | [Rogasch et al. (2017)](https://doi.org/10.1016/j.neuroimage.2016.10.031) |  |
| TMS-EEG | TMS-EEG |  |  |  | [Atluri et al. (2016)](https://doi.org/10.3389/fncir.2016.00078) |  |
|  |  |  |  |  |  |  
