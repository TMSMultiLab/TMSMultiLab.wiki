Many TMS protocols and experiments require very precise control over the times at which different things happen. By configuring your hardware and software correctly, under typical circumstances you can achieve timing latencies and errors of less than one millisecond. If you need even more temporal precision than this (eg, for sub-millisecond resolution paired-pulse TMS designs), you will need more skill at configuring your hardware (or a TMS device that does it for you).

## Timing the presentation of information
In general, you should not trust the timing information provided by any one piece of software (eg Matlab, Signal) or hardware (eg Magstim, CED). Wherever possible, you will need a second machine running independently to check the actual timings of the events in your experiment. The PC running your experimental software (eg) Matlab will be the 'Master' device, and the on-board processor in the data aquisition unit (eg CED, PowerLab) will be the 'Slave' device, passively receiving information from the other machines and aligning all the data to the same time-stamp with (very!) high reliability.

In studies of vision, for example, researchers will place a photo-diode on the display screen so that when their stimulus appears on screen, a small electrical pulse will be sent to an external data-acquisition device that can independently record the precise timing of electrical signals. Because display screens may refresh only 60-100 times per second, the latency between the computer requesting a stimulus to display onscreen and it actually appearing could be as much as 10-17ms.

In TMS studies, you can configure your software (eg Matlab) to send a trigger signal to the TMS device (eg Magstim), and set the TMS device to send a trigger to the data acquisition device (eg CED) so that you have a precise record of when the TMS was given. Recording these signals as a 'trigger' or 'comment' (or even simpler: as a voltage) in your data acquisition device will ensure accurate timing in the analysis of MEP signals.

## Connecting your TMS machine to other machines
The two most useful connctions between TMS and other machines are likely to be for: 1) Triggering the TMS automatically from a computer, and 2) Recording the time that TMS was triggered either on a computer or on an external data-acquisition device

### Triggering the TMS to start from a computer
All (good) experimental programs (Matlab, PsychoPy, LabView, even E-prime or Presentation) will allow you to send ~5V TTL pulses ([transistor-transistor logic](https://en.wikipedia.org/wiki/Transistor%E2%80%93transistor_logic) over several different output ports (serial/RS-232, parallel, USB, via National Instruments cards, and you could likely do it using the audio output! - not recommended).

Depending on how the TTL pulses are sent from the host PC, there may be a (quite!) variable delay between requesting the trigger and it being sent. At least part of this delay may be measured in the PC itself, for example using Matlab's ['Profiler' tool](https://uk.mathworks.com/help/matlab/matlab_prog/profiling-for-improving-performance.html).

### Recording the time of TMS on an external data acquisition device

### Recording the time of TMS on a computer

### TTL inputs

