# Preamble
The AV Latency.com software tools are built on the idea of using a piece of electronics hardware that has two audio outputs, an analog audio signal and a digital audio signal, that have a predictable time offset between the two types of audio output. After this time offset is measured, this hardware can be used as a point of reference for measuring the audio latency of other digital audio [sink devices](https://avlatency.com/terminology/#sink-device).

This page describes the process used to accurately measure the time offset between analog and HDMI audio signals.

# Measurement Results
## Offset Between Analog and HDMI Audio Outputs
Measurements revealed that the number of channels or the bit depth of the audio format did not have a notable impact on the time offset between HDMI audio and analog audio output of the [HDV-MB01 HDMI audio extractor](https://github.com/AVLatency/Latency-Measurement/wiki/HDV-MB01).

Positive value means that analog leads HDMI, negative value means HDMI leads analog.
<table>
<thead>
  <tr>
    <th>Sample Rate</th>
    <th><a href="https://github.com/AVLatency/Latency-Measurement/wiki/HDV-MB01">HDV-MB01</a></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>44.1 kHz</td>
    <td>−0.1197 ms</td>
  </tr>
  <tr>
    <td>48 kHz</td>
    <td>-0.1030 ms</td>
  </tr>
  <tr>
    <td>96 kHz</td>
    <td>-0.0100 ms</td>
  </tr>
  <tr>
    <td>192 kHz</td>
    <td>0.0181 ms</td>
  </tr>
</tbody>
</table>

Detailed measurements can be found here: [HDV-MB01 analog audio vs. HDMI audio output offset measurements](research/devices/HDV-MB01/HDV-MB01_Analog-Analog_Offsets.xlsx)

# Measurement Process

There are two signal types for HDMI audio, TMDS and FRL. This method describes measuring TMDS HDMI audio.

In TMDS HDMI audio, audio packets are contained in data islands within the video signal's horizontal and vertical blanking regions. The bandwidth of an HDMI signal is very high, so it requires very expensive and very specialized equipment to perform bit-perfect capture of a TMDS data pair.

But we don't need to fully decode an HDMI signal to understand when audio data has changed. Instead, we can measure audio latency through manipulation of the source audio and video and spectral analysis of a bandwidth limited analog representation of the HMDI signal. In short, the colour of the video lines are manipulated to result in what appears to a low bandwidth oscilloscope as high frequency with high attenuation. Conversely, the audio tone is manipulated to appear as low frequency with low attenuation. This allows us to visualize the change in audio data as a change in amplitude on the low bandwidth oscilloscope’s voltage axis.

Before measuring the offset between the HDMI audio output and the analog audio output of a dual-output reference device, such as an HDMI audio extractor, it is important to first prove that this method of accurately measuring audio latency at the electrical level is possible. We start by connecting a 300 MHz oscilloscope via a simple 10x probe to the positive TMDS Data2 pin of the HMDI signal. Because we are depending on attenuation of higher frequencies of the analog representation of the HDMI electrical signal, it's actually helpful to have a couple of full-length HDMI cables involved. Here I'm using two 6 foot HDMI cables with a cable breakout that I made. Lots of noise gets in and the signal quality degrades, but that's actually helpful for this bandwidth limited approach. In fact, it's important that the analog electrical signal entering the oscilloscope does not have a high quality digital signal because we want a high attenuation of higher frequency signals.

[<img src="images/HDMI-Audio-Measurement/oscilloscope-probe-setup.jpg" alt="Oscilloscope probe setup" />](images/HDMI-Audio-Measurement/oscilloscope-probe-setup.jpg)

[<img src="images/HDMI-Audio-Measurement/HDMI-Signal.png" alt="HDMI signal" />](images/HDMI-Audio-Measurement/HDMI-Signal.png)

We can see the horizontal blanking regions, and it's possible we're even looking at the data island that hosts the audio packets, but it's very hard to see from the overall view of the signal where a change in these audio packets might happen. The next step is to increase the analog frequency of this electrical signal during the video lines, which will increase the signal attenuation and decrease the visual size of the video lines on the oscilloscope's view.

This might sound difficult, but it's as simple as opening Photoshop and making a full screen colour appear on the display. Then gradually change the brightness, one step at a time to find a colour that results in a high frequency TMDS signal during the video lines. For these specific signal parameters (1080p 24 Hz), I found that #545454 was best at attenuating the video lines by increasing their analog electrical frequency:

[<img src="images/HDMI-Audio-Measurement/HDMI-Signal-color545454.png" alt="HDMI signal with colour #545454" />](images/HDMI-Audio-Measurement/HDMI-Signal-color545454.png)

Now it's much easier to see a change in the horizontal blanking regions when zoomed out. The audio signal is prepared by by the [Audio Generator and Driver Check](https://github.com/AVLatency/Latency-Measurement/wiki/Audio-Generator-and-Driver-Check) tool, which generates a repeating 100 ms pattern that has unique sample patterns that are easy to visually identify. This tool allows us to change the volume of the audio output, which will change the audio packet data and allow us to control the resulting analog frequency. I found a volume level of 0.632 to result in very clear changes in audio packet data due to a low analog frequency that has low attenuation:

[<img src="images/HDMI-Audio-Measurement/HDMI-Audio-Improved-Signal.png" alt="HDMI signal with improved analog electrical signal" />](images/HDMI-Audio-Measurement/HDMI-Audio-Improved-Signal.png)

Now that our HDMI signal is easy to visually analyze, let's add on an audio recording from an AV receiver to get an accurate audio latency measurement:

[<img src="images/HDMI-Audio-Measurement/Reference-HDMI-Audio-Latency-Measurement-Marantz.png" alt="HDMI audio latency measurement" />](images/HDMI-Audio-Measurement/Reference-HDMI-Audio-Latency-Measurement-Marantz.png)

This measurement comes in at 5.5 ms between the time the audio data was transmitted over HDMI and when the audio is presented as sound by the AV receiver. In this test, the microphone was placed less than a centimeter from the speaker driver, so very little latency was added due to distance from the speaker. The same test could be repeated with a direct connection to the speaker output, which may result in around 0.1 ms less audio latency.

## Measuring an Output Offset

Now that we have demonstrated that it is possible to measure audio latency using this method, we will measure the offset between the HMDI audio output and the analog audio output of a dual-output reference device.

Here is a capture of an 800x600 60 Hz HDMI signal and an analog audio signal on a 300 MHz oscilloscope. The audio pattern was generated by the [Audio Generator and Driver Check](https://github.com/AVLatency/Latency-Measurement/wiki/Audio-Generator-and-Driver-Check) tool, which, as mentioned previously, generates a repeating 100 ms pattern that has unique sample patterns that are easy to visually identify. The HDMI and analog audio signals were generated by the [HDV MB01](https://github.com/AVLatency/Latency-Measurement/wiki/HDV-MB01) audio extractor. In this 27.96 ms long capture, you can see one vertical blanking region and changes in the horizontal blanking regions that align perfectly to the analog audio signal. This shows that the analog audio signal and the HDMI audio signal have a very small offset from each other.

[<img src="images/HDMI-Audio-Measurement/hdmi-300MHz-capture.png" alt="300 MHz capture of an HDMI signal" />](images/HDMI-Audio-Measurement/hdmi-300MHz-capture.png)

If we zoom in on one of these changes in audio signal, we can see each individual horizontal blanking region and notice the change in audio data that causes a visual spike in the analog representation of this HDMI pin:

[<img src="images/HDMI-Audio-Measurement/hdmi-audio-packet-change.png" alt="HDMI audio packet change" />](images/HDMI-Audio-Measurement/hdmi-audio-packet-change.png)

We can assume that audio data transmission begins around the time of the first horizontal blanking region that contains a different analog representation. This means that presentation of the audio signal by a sink device with zero audio latency should occur sometime within that line of video, before the completion of the following horizontal blanking region.

[<img src="images/HDMI-Audio-Measurement/hdmi-audio-presentation-region.png" alt="HDMI audio presentation region" />](images/HDMI-Audio-Measurement/hdmi-audio-presentation-region.png)

It is not possible with this measurement method to know exactly when, within this 31 microsecond period, that audio data should begin, so the mid point of these two horizontal blanking regions is used for offset measurements.

[<img src="images/HDMI-Audio-Measurement/HDMI-Audio-offset-measurement.png" alt="HDMI audio offset measurement" />](images/HDMI-Audio-Measurement/HDMI-Audio-offset-measurement.png)

We can now measure the offset between HDMI audio and analog audio by measuring the time difference between the start of a change in analog audio and the mid-point of the two horizontal blanking regions where audio data has begun. In this case, the offset is only 32.7 microseconds, or about 0.033 milliseconds, with the analog signal leading the HDMI audio signal.