The set of tools in the [Threshold-Finder](https://github.com/TheHandLab/TMSMultiLab/tree/main/Threshold-Finder) directory automates the process of finding [motor thresholds](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Thresholds) from TMS and EMG data.

The first version uses a [National Instruments data acquisition card](https://www.ni.com/en/shop/hardware-portfolio/daq-sensor-io/multifunction-i-o.html) (NI-DAq) to read EMG data into [Matlab](https://uk.mathworks.com/products/matlab.html), and controls a MagStim TMS system using a serial port ([RS232](https://en.wikipedia.org/wiki/RS-232)) interface.

In principle, any signal conditioner (i.e., an EMG amplifier such as AD Instruments, BioPac, CED, Delsys or Digitimer) should be able to output voltage data to the NIDAq. The Matlab code then sets up communication with the NIDAq, controls the TMS Machine using the [MAGIC toolbox](https://github.com/nigelrogasch/MAGIC/releases), and runs one of several algorithms to find the motor threshold.

# Requirements

1. EMG data acquisition system (from which you can output real-time signal data to:)
2. National Instruments data acquisition card with at least 2 anaologue and 2 digital channels
3. Matlab (Built in Version 2023a, but not tested yet)
4. [MAGIC toolbox](https://github.com/nigelrogasch/MAGIC/releases)
5. TMS system that can be controlled by the MAGIC toolbox (e.g., MagStim, DuoMag, Magventure)
6. Cables and other hardware to connect all these things

