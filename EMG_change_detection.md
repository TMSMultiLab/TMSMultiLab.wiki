EMG is a continuously-varying signal, ranging from the complete absence of EMG to intense activity. How do you measure when the signal changes - increases or decreases, onset or offset?

This problem is closely related to that of [MEP onset](https://github.com/TMSMultiLab/TMSMultiLab/wiki/MEP-latency), MEP offset, and [silent period](https://github.com/TMSMultiLab/TMSMultiLab/wiki/Silent-periods) measurement.

The 'gold standard' or 'ground truth' has traditionally been a human observer's judgement.

# EMG onset measurement

| Method<br>Citation/Links | TMSMultiLab versions | Sample | Filtering | Windows | Detection principles | Notes |
|-|-|-|-|-|-|-|
| [Hodges & Bui 1996](https://doi.org/10.1016/s0013-4694(96)95190-5) |  | 300 trials postural task | 10-1000Hz; Low-pass: 10, 50, 500 | 10, 25, 50ms | 1st sample > M+ (1,2,3)SD for 10/25/50ms | 27 methods (3x3x3) |
|  |  |  |  |  |  |  |