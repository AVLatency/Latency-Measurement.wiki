# Preamble
The [HDMI to ARC, eARC, or S/PDIF Latency](https://github.com/AVLatency/Latency-Measurement/wiki/HDMI-to-ARC,-eARC,-or-SPDIF-Latency) tool requires an ARC, eARC, or S/PDIF DAC that has a consistent [audio latency](https://avlatency.com/terminology/#audio-latency) between audio formats to use as a reference for measuring [HDMI to ARC, eARC, or S/PDIF Latency](https://avlatency.com/terminology/#hdmi-to-arc-earc-or-s-pdif-latency).

This page describes the process used to accurately measuring this latency.

# Audio Latency Measurement Results

<table>
<thead>
  <tr>
    <th>Sample Rate</th>
    <th>Bit Depth</th>
    <th>Channels</th>
    <th>Speakers</th>
    <th><a href="https://github.com/AVLatency/Latency-Measurement/wiki/CV121AD">CV121AD</a> ARC to Analog</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>44100</td>
    <td>16</td>
    <td>2</td>
    <td>FR_FL</td>
    <td>0.128 ms</td>
  </tr>
  <tr>
    <td>44100</td>
    <td>16</td>
    <td>3</td>
    <td>LFE_FR_FL</td>
    <td>0.129 ms</td>
  </tr>
  <tr>
    <td>44100</td>
    <td>16</td>
    <td>4</td>
    <td>RR_RL_FR_FL</td>
    <td>0.129 ms</td>
  </tr>
  <tr>
    <td>44100</td>
    <td>16</td>
    <td>6</td>
    <td>RR_RL_FC_LFE_FR_FL</td>
    <td>0.129 ms</td>
  </tr>
  <tr>
    <td>44100</td>
    <td>16</td>
    <td>8</td>
    <td>RRC_RLC_RR_RL_FC_LFE_FR_FL</td>
    <td>0.125 ms</td>
  </tr>
  <tr>
    <td>44100</td>
    <td>24</td>
    <td>2</td>
    <td>FR_FL</td>
    <td>0.132 ms</td>
  </tr>
  <tr>
    <td>44100</td>
    <td>24</td>
    <td>3</td>
    <td>LFE_FR_FL</td>
    <td>0.136 ms</td>
  </tr>
  <tr>
    <td>44100</td>
    <td>24</td>
    <td>4</td>
    <td>RR_RL_FR_FL</td>
    <td>0.13 ms</td>
  </tr>
  <tr>
    <td>44100</td>
    <td>24</td>
    <td>6</td>
    <td>RR_RL_FC_LFE_FR_FL</td>
    <td>0.128 ms</td>
  </tr>
  <tr>
    <td>44100</td>
    <td>24</td>
    <td>8</td>
    <td>RRC_RLC_RR_RL_FC_LFE_FR_FL</td>
    <td>0.134 ms</td>
  </tr>
  <tr>
    <td>48000</td>
    <td>16</td>
    <td>2</td>
    <td>FR_FL</td>
    <td>0.123 ms</td>
  </tr>
  <tr>
    <td>48000</td>
    <td>16</td>
    <td>3</td>
    <td>LFE_FR_FL</td>
    <td>0.12 ms</td>
  </tr>
  <tr>
    <td>48000</td>
    <td>16</td>
    <td>4</td>
    <td>RR_RL_FR_FL</td>
    <td>0.128 ms</td>
  </tr>
  <tr>
    <td>48000</td>
    <td>16</td>
    <td>6</td>
    <td>RR_RL_FC_LFE_FR_FL</td>
    <td>0.118 ms</td>
  </tr>
  <tr>
    <td>48000</td>
    <td>16</td>
    <td>8</td>
    <td>RRC_RLC_RR_RL_FC_LFE_FR_FL</td>
    <td>0.119 ms</td>
  </tr>
  <tr>
    <td>48000</td>
    <td>24</td>
    <td>2</td>
    <td>FR_FL</td>
    <td>0.12 ms</td>
  </tr>
  <tr>
    <td>48000</td>
    <td>24</td>
    <td>3</td>
    <td>LFE_FR_FL</td>
    <td>0.12 ms</td>
  </tr>
  <tr>
    <td>48000</td>
    <td>24</td>
    <td>4</td>
    <td>RR_RL_FR_FL</td>
    <td>0.118 ms</td>
  </tr>
  <tr>
    <td>48000</td>
    <td>24</td>
    <td>6</td>
    <td>RR_RL_FC_LFE_FR_FL</td>
    <td>0.12 ms</td>
  </tr>
  <tr>
    <td>48000</td>
    <td>24</td>
    <td>8</td>
    <td>RRC_RLC_RR_RL_FC_LFE_FR_FL</td>
    <td>0.121 ms</td>
  </tr>
  <tr>
    <td>96000</td>
    <td>16</td>
    <td>2</td>
    <td>FR_FL</td>
    <td>0.052 ms</td>
  </tr>
  <tr>
    <td>96000</td>
    <td>16</td>
    <td>3</td>
    <td>LFE_FR_FL</td>
    <td>0.053 ms</td>
  </tr>
  <tr>
    <td>96000</td>
    <td>16</td>
    <td>4</td>
    <td>RR_RL_FR_FL</td>
    <td>0.059 ms</td>
  </tr>
  <tr>
    <td>96000</td>
    <td>16</td>
    <td>6</td>
    <td>RR_RL_FC_LFE_FR_FL</td>
    <td>0.058 ms</td>
  </tr>
  <tr>
    <td>96000</td>
    <td>16</td>
    <td>8</td>
    <td>RRC_RLC_RR_RL_FC_LFE_FR_FL</td>
    <td>0.061 ms</td>
  </tr>
  <tr>
    <td>96000</td>
    <td>24</td>
    <td>2</td>
    <td>FR_FL</td>
    <td>0.06 ms</td>
  </tr>
  <tr>
    <td>96000</td>
    <td>24</td>
    <td>3</td>
    <td>LFE_FR_FL</td>
    <td>0.056 ms</td>
  </tr>
  <tr>
    <td>96000</td>
    <td>24</td>
    <td>4</td>
    <td>RR_RL_FR_FL</td>
    <td>0.058 ms</td>
  </tr>
  <tr>
    <td>96000</td>
    <td>24</td>
    <td>6</td>
    <td>RR_RL_FC_LFE_FR_FL</td>
    <td>0.046 ms</td>
  </tr>
  <tr>
    <td>96000</td>
    <td>24</td>
    <td>8</td>
    <td>RRC_RLC_RR_RL_FC_LFE_FR_FL</td>
    <td>0.056 ms</td>
  </tr>
  <tr>
    <td>192000</td>
    <td>16</td>
    <td>2</td>
    <td>FR_FL</td>
    <td>0.02 ms</td>
  </tr>
  <tr>
    <td>192000</td>
    <td>16</td>
    <td>3</td>
    <td>LFE_FR_FL</td>
    <td>0.028 ms</td>
  </tr>
  <tr>
    <td>192000</td>
    <td>16</td>
    <td>4</td>
    <td>RR_RL_FR_FL</td>
    <td>0.026 ms</td>
  </tr>
  <tr>
    <td>192000</td>
    <td>16</td>
    <td>6</td>
    <td>RR_RL_FC_LFE_FR_FL</td>
    <td>0.025 ms</td>
  </tr>
  <tr>
    <td>192000</td>
    <td>16</td>
    <td>8</td>
    <td>RRC_RLC_RR_RL_FC_LFE_FR_FL</td>
    <td>0.017 ms</td>
  </tr>
  <tr>
    <td>192000</td>
    <td>24</td>
    <td>2</td>
    <td>FR_FL</td>
    <td>0.025 ms</td>
  </tr>
  <tr>
    <td>192000</td>
    <td>24</td>
    <td>3</td>
    <td>LFE_FR_FL</td>
    <td>0.023 ms</td>
  </tr>
  <tr>
    <td>192000</td>
    <td>24</td>
    <td>4</td>
    <td>RR_RL_FR_FL</td>
    <td>0.029 ms</td>
  </tr>
  <tr>
    <td>192000</td>
    <td>24</td>
    <td>6</td>
    <td>RR_RL_FC_LFE_FR_FL</td>
    <td>0.056 ms</td>
  </tr>
  <tr>
    <td>192000</td>
    <td>24</td>
    <td>8</td>
    <td>RRC_RLC_RR_RL_FC_LFE_FR_FL</td>
    <td>0.016 ms</td>
  </tr>
</tbody>
</table>

The [HDMI to ARC, eARC, or S/PDIF Latency](https://github.com/AVLatency/Latency-Measurement/wiki/HDMI-to-ARC,-eARC,-or-SPDIF-Latency) tool uses the 2ch-48kHz-16bit latency value of 0.123 ms because the ARC audio format output by the DUT (e.g. a TV) cannot be known. 2ch-48kHz-16bit is a common format that is most likely to be output by the DUT. Because there is a very small variance in latency based on audio format, this does not significantly affect audio latency measurement results if the DUT outputs a different ARC audio format.

# Measurement Process
## Measuring the Audio Offset
A [Murideo 8K SEVEN Generator](https://www.murideo.com/mu-gen-seven-g8k.html) was used to generate the ARC audio signal. A Saleae Logic Pro 8 was used to measure the audio time offset between ARC and analog audio signals. The audio pattern was generated by the [Audio Generator and Driver Check](https://github.com/AVLatency/Latency-Measurement/wiki/Audio-Generator-and-Driver-Check) tool. This tool generates a repeating 100 ms pattern that has unique sample patterns that are easy to visually identify.

[<img src="images/ARC-Measurement/Visually-Identifiable-Test-Pattern.png" alt="100 ms test pattern that is easy to visually identify" />](images/ARC-Measurement/Visually-Identifiable-Test-Pattern.png)

A form of bandwidth filtering on the digital signal is then used to determine approximately where the digital signal for these samples is. You can see that the digital signal, sampled at 3.125 MS/s as shown in "A1 ARC" in the previous image, clearly matches the analog signal. This shows that there is a very small time offset between the digital signal and analog signal.

[<img src="images/ARC-Measurement/latency-measurement.png" alt="Final latency measurement of 0.024 ms" />](images/ARC-Measurement/latency-measurement.png)

In this recording of a [CV121AD](https://github.com/AVLatency/Latency-Measurement/wiki/CV121AD) DAC, the ARC audio latency was measured as only 62.881 microseconds, or 0.063 milliseconds