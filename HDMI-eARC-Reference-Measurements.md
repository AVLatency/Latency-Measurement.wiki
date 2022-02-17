# Preamble
The [HDMI to ARC, eARC, or S/PDIF Latency](https://github.com/AVLatency/Latency-Measurement/wiki/HDMI-to-ARC,-eARC,-or-SPDIF-Latency) tool requires an ARC, eARC, or S/PDIF DAC that has a consistent [audio latency](https://avlatency.com/terminology/#audio-latency) between audio formats to use as a reference for measuring [HDMI to ARC, eARC, or S/PDIF Latency](https://avlatency.com/terminology/#hdmi-to-arc-earc-or-s-pdif-latency).

This page describes the process used to accurately measuring this latency.

# Audio Latency Measurement Results

[SHARC v1](https://github.com/AVLatency/Latency-Measurement/wiki/SHARCv1): 0 ms

The Thenaudio SHARC DAC has no detectable audio latency when it was provided different eARC audio formats. In the future, I may improve on the accuracy of these measurements using a higher bandwidth oscilloscope.

# Measurement Process
## Measuring the Audio Offset
A [Murideo 8K SEVEN Generator](https://www.murideo.com/mu-gen-seven-g8k.html) was used to generate the eARC audio signal. A Saleae Logic Pro 8 was used to measure the audio time offset between eARC and analog audio signals.

To create an audio test pattern that is easy to identify, the output volume was adjusted periodically.

[<img src="images/eARC-Measurement/Visually-Identifiable-Test-Pattern.png" alt="100 ms test pattern that is easy to visually identify" />](images/eARC-Measurement/Visually-Identifiable-Test-Pattern.png)

A form of bandwidth filtering on the digital signal is then used to determine approximately where the digital signal for these samples is. You can see that the digital signal, sampled at 12.5 MS/s as shown in "A1 eARC" in the previous image, clearly matches the analog signal. This shows that there is a very small time offset between the digital signal and analog signal.

[<img src="images/eARC-Measurement/latency-measurement.png" alt="Final latency measurement of 0.024 ms" />](images/eARC-Measurement/latency-measurement.png)

In this recording of a [CV121AD](https://github.com/AVLatency/Latency-Measurement/wiki/CV121AD) DAC, the eARC audio latency was measured as only 62.881 microseconds, or 0.063 milliseconds.