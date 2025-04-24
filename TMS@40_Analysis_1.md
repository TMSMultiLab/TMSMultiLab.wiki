### Measures 

- Using neuronavigation - which does allow coil position to be tracked, use coil position as a covariate.
    How will this work with power analysis? Pre-registration? Change the design complexity?
    More accurate across sessions?

- How important is the deviation of a target when we don't know the exact anatomy?
    - Setting thresholds within a wider 'target area'?

- Should at least be monitored. 

- Individual variability with the experimenter - should this be kept consistent?

- Individual-subject variability should be considered

- If you have the ability to capture the information about coil position (and other parameters) then this should be recorded.

- If you don't have neuronavigvation
    some sort of 'ink delivery system' on the coil showing the hotspots and where was triggered
    video record the session? Have a trajectory motion tracking system showing the coil movement over time
    
- What is the cost/benefit trade-off?

- Pre- and post-tests (either behavioural or neuro), depending on design

- Categorization of TMS studies (TMS only, TMS-EEG, TMS-fMRI etc.) and their specific preprocessing etc.
    - behavioural data: excluding trials taking too long etc.
    - MEP: normalisation; excluding trials without triggering MEP? sensitivity analysis?
    - EEG: 'standerdised preprocessing pipeline' (Marta's keynote talk)

- Reject trials that TMS missed the hotspot? (e.g.>5mm when with neuronavigation) or taking neuronavigation data as a covariate. Exclude participants if too many trial rejection.

- To prevent practice/learning effect for higher cognitive tasks: a lot of practice beforehand.

- Experimental logs to record anything wrong. 

- Stimulation/stimulus markers are important. Record reaction time/accuracy together with other behavioural/neuro output (might be useful)

- Flexibility of pipelines 

- Randomisation of trials across subjects (any interaction between trial orders and participants' behaviour) - and do care about details of randomisation (e.g., setting 'seeds' vs. pseudo-randomisation).


### Modelling what went wrong during the experiment?

- If somebody isn't comfortable, they withdraw from the study, rather than reducing the stimulation.
   This may be dependent on the protocol being used and the parameters e.g.  if stimulating sub-threshold then there may be more room to adjust.

- Prepare the participants in advance of the main experimental session with a familiarization session. Better reliability using this type of method, especially for multi-session labs. You can determine participant suitability in advance e.g. can they tolerate the stimulation you want to do.

- Deviation from the 'threshold' would then add more variability in the data - how should this be approached? Should they be excluded? Should this even be done?

- Participant comfort as a potential confound. Can this be captured, e.g. using a questionnaire?

- Changing the coil position if something is uncomfortable? Very small adjustments in coil position may be tolerable? A small change in coil position may only have a small impact on the TMS. How would this be captured?

- Send adverse effect form after session to assess these


### Participant 

- Making a note of any participant related 'things' e.g. movement, sneezes to exclude the trial? Or at least make a note of the trial. How should you track how many pulses have been delivered and which stimulus was impacted? Would depend on the type of TMS being delivered. Post-processing procedures?

- Building this into the design of the study so you can monitor and make a note of this information.
     Using assistants to help with practical elements of the session (e.g. monitoring the participant, taking notes).
     Second set of eyes is important. 

### Normalization

- No clear guidelines about normalization. Always report if you do normalization (in which way, on which kind of data).
- it's supposed that the data should be normal distributed? and it's helpful for parametric analysis
- Compare results before- and after- normalization (into suppplementary of the paper)

## Outliers
- Task dependent, do we report with and without outlier removal?
- Maybe better to have transparent reporting so that people know what you did rather than having strict 'this is what you should do'
- assuming that the mean represents a true mean when doing SD
- If you have huge N number you might remove it, whereas if you have a small N you may be inclined to keep it (you would have less idea of true distribution'
- Should maybe decide what an outlier would be before you start
- Could report median over mean (or report both)

## Transformation of data
- Think transparency is important, there is no set way of doing this
- Important to check for stats assumptions e.g. normality

## Temporal filtering
- Difficult, because is the lapse due to the TMS or tiredness etc
- Something to be considered during experimental design 
- In terms of TMS-EEG, closed loop stimulation could account for e.g. changes in individual alpha frequency over time









