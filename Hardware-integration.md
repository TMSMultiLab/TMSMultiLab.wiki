Many TMS protocols and experiments require very precise control over the times at which different things happen. By configuring your hardware and software correctly, under typical circumstances you can achieve timing latencies and errors of less than one millisecond. If you need even more temporal precision than this (eg, for sub-millisecond resolution paired-pulse TMS designs), you will need more skill at configuring your hardware (or a TMS device that does it for you).

In general, you should not trust the timing information provided by any one piece of software or hardware. Wherever possible, you will need a second machine running independently to check the timings. In studies of vision, for example, researchers will place a photo-diode on the display screen so that when their stimulus appears on screen, a small electrical pulse will be sent to an external data-acquisition device that can independently record the precise timing of electrical signals. Because display screens may refresh only 60-100 times per second, the latency between the computer requesting a stimulus to display onscreen and it actually appearing could be as much as 10-17ms.



## Connecting your TMS machine to other machines
The two most useful connctions between TMS and other machines are likely to be for: 1) Triggering the TMS automatically from a computer, and 2) Recording the time that TMS was triggered either on a computer or on an external data-acquisition device

### Triggering the TMS to start from a computer

### Recording the time of TMS on an external data acquisition device

### Recording the time of TMS on a computer

### TTL inputs

