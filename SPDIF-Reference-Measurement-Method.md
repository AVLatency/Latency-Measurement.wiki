# Preamble
The AV Latency.com software tools are built on the idea of using a piece of electronics hardware that has two audio outputs, an analog audio signal and a digital audio signal, that have a predictable time offset between the two types of audio ouptut. After this time offset is measured, this hardware can be used as a point of reference for measuring the audio latency of other digital audio [sink devices](https://avlatency.com/terminology/#sink-device).

This page describes the process used to accurately measure this time offset between analog and S/PDIF digital audio outputs.

# Converting Optical to Voltage
The [EAPLRAA4 Fiber Optic Receiver](https://everlightamericas.com/index.php?controller=attachment&id_attachment=788) was used to convert the optical signal into a voltage signal. This receiver performs the conversion to voltage with a delay of only 120 nanoseconds in a worst case.

<img src="images/SPDIF-Measurement/EAPLRAA4-circuit.jpg" alt="EAPLRAA4 Fiber Optic Receiver with in a simple circuit" />

# Process for Measuring Audio Offset
A Saleae Logic Pro 8 was used to measure the audio time offset between analog and S/PDIF audio signals.

When recording at a high bandwidth, it was not trivial to visually see the audio signal represented in the digital S/PDIF signal. Here is an example of a 16-bit 48 kHz S/PDIF signal alongside the analog audio recording:

[<img src="images/SPDIF-Measurement/HDV-MB01_SPDIF-48kHz_zoomed-out.png" alt="HDV-MB01 S/PDIF 48 kHz zoomed out" />](images/SPDIF-Measurement/HDV-MB01_SPDIF-48kHz_zoomed-out.png)

And zoomed in...

[<img src="images/SPDIF-Measurement/HDV-MB01_SPDIF-48kHz_zoomed-in.png" alt="HDV-MB01 S/PDIF 48 kHz zoomed in" />](images/SPDIF-Measurement/HDV-MB01_SPDIF-48kHz_zoomed-in.png)

Of course, with the right protocol analyzer or manual effort, it is possible to decode the audio blocks and determine when the audio begins to be sent via S/PDIF. But for this measurement a simpler approach was used: By reducing the Saleae analog sample rate, which acts as a type of bandwidth filter, it became easy to see changes in the digital signal which clearly match the audio signal that they represent:

[<img src="images/SPDIF-Measurement/HDV-MB01_SPDIF-48kHz_reduced-sample-rate.png" alt="HDV-MB01 S/PDIF 48 kHz with reduced sample rate" />](images/SPDIF-Measurement/HDV-MB01_SPDIF-48kHz_reduced-sample-rate.png)

When viewing a 16-bit 192 kHz S/PDIF signal, the effectiveness of this approach became even more clear:

[<img src="images/SPDIF-Measurement/HDV-MB01_SPDIF-192kHz_zoomed-out.png" alt="HDV-MB01 S/PDIF 192 kHz zoomed-out" />](images/SPDIF-Measurement/HDV-MB01_SPDIF-192kHz_zoomed-out.png)

There is one part of the audio test signal that contains one high followed by one low sample, at the same rate being measured. This highlights the S/PDIF audio block where these two audio samples live very clearly. We use the approximate center of this data as the digital marker:

[<img src="images/SPDIF-Measurement/HDV-MB01_SPDIF-192kHz_digital-marker.png" alt="HDV-MB01 S/PDIF 192 kHz digtal marker" />](images/SPDIF-Measurement/HDV-MB01_SPDIF-192kHz_digital-marker.png)

Finally, a second marker can be placed in the middle point of the two samples. You can see that the DAC is not capable of producing a perfectly clean high frequency two-sample signal, but the middle of these two peaks likely represents the middle of the high and low samples of the audio stream.

[<img src="images/SPDIF-Measurement/HDV-MB01_SPDIF-192kHz_offset.png" alt="HDV-MB01 S/PDIF 192 kHz offset" />](images/SPDIF-Measurement/HDV-MB01_SPDIF-192kHz_offset.png)

In this recording of a [HDV-MB01](https://github.com/AVLatency/Latency-Measurement/wiki/HDV-MB01), the offset between analog and S/PDIF audio output was measured as only 26.93 microseconds, or 0.03 milliseconds, with the S/PDIF output leading the analog output. It is possible to be even more precise with these measurements by understanding the data inside the S/PDIF audio blocks, but it is clear that the additional accuracy of this visual analysis has less than 0.1 milliseconds of error.