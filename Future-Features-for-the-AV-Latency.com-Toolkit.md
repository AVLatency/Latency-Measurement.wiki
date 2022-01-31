The following list of features may be added to the AV Latency.com toolkit at some point in the future. These require time to develop and time to trial and error with new hardware. Please [let me know](https://avlatency.com/contact/) if you are interested in any of the following so I can dedicate time and effort into making them happen.

# Relative Audio Latency (Relative Bluetooth Audio Latency, etc.)
While it is difficult to accurately measure the audio latency of a Bluetooth device, it is relatively trivial to measure the audio latency of a Bluetooth device **relative** to the audio latency of another audio device, e.g. wired analog headphone output, of a Windows computer. While this is very different than an accurate audio latency measurement, it would be a useful and precise comparison that could be used in reviews of Bluetooth devices.

# HDMI FRL Support
[FRL](https://www.murideo.com/frl-data-rate-chart.html) is a new transport mode introduced in HDMI 2.1 that allows for bitrates higher than 18 Gbps and other new features. HDMI Audio Devices that are currently compatible with the AV Latency.com Toolkit only support the older TMDS transport mode.

When FRL HDMI Audio Extractors become commonly available, a new option may be supported. A currently available possibility is the [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/), which would allow for FRL measurements. A more expensive option could be the [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html). When available, the [WolfPack HDTVHDMX0016M1 (separate audio option)](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html) may be another suitable device.

# HDMI Dolby & DTS Support
An HDMI Audio Extractor that passes through encoded audio, but also decodes audio to its analog output would be suitable for use in measuring Dolby or DTS HDMI audio latency. The previously mentioned [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/), [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html), and [WolfPack HDTVHDMX0016M1 (separate audio option)](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html) may be capable of this.

# S/PDIF Dolby & DTS Support
It is possible that some S/PDIF audio devices are capable of outputting analog audio and multichannel-encoded S/PDIF audio at the same time with a constant offset between both. And example may be the [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html) or the [WolfPack HDTVHDMX0016M1](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html).

The [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/) would not be useful for measuring S/PDIF audio latency because of the combined S/PDIF and analog audio output; measuring S/PDIF audio latency requires output via both S/PDIF and analog at the same time.

# HDMI ARC and eARC Support
HDMI ARC and eARC audio latency could be measured by using a [Thenaudio ZONE-2 eARC Audio Processor](https://www.thenaudio.com/product/zone-2-earc-audio-processor/) as a reference device.

[//]: # "Unfortunately, initial tests revealed that this device is not entirely reliable as an ARC-to-analog device or as an ARC passthrough device, both of which are important capabilities that must be have high compatibility with TVs and soundbars/AVRs. Future firmware updates may improve compatibility issues with this device."

[//]: # "If the Thenaudio ZONE-2 was improved to have higher compatibility, "
ARC and eARC audio latency could be measured in two ways:
## 1) ARC/eARC Transmitter Latency
This latency is the audio latency introduced by the ARC/eARC signal being transmitted by a device such as a TV.

To measure this, the ZONE-2 would be connected between the ARC/eARC output of the TV and the ARC/eARC input of the soundbar/AVR. An HDMI audio extractor, like the [HDV-MB01](https://github.com/AVLatency/Latency-Measurement/wiki/HDV-MB01), would be placed between the source computer and the TV. The offset between analog audio of the ZONE-2 and the HDMI audio extractor would be used to calculate the HDMI ARC/eARC transmitter latency.

## 2) ARC/eARC Receiver Latency
This latency is the audio latency introduced by the ARC/eARC signal being turned into final sound presentation by a soundbar or AVR.

To measure this, the ZONE-2 would be connected between the ARC/eARC output of the TV and the ARC/eARC input of the soundbar/AVR. The offset between analog audio of the ZONE-2 and the sound output of the soundbar/AVR would be used to calculate the HDMI ARC/eARC receiver latency.

# Alternative HDMI ARC and eARC Support
It is possible to measure ARC and eARC without using the Thenaudio ZONE-2, but instead by using some other ARC/eARC audio device as a reference. In this case, the software must be designed differently than existing AV Latency.com Toolkit apps. The usability of this new software method would be more problematic than with other methods. Measuring ARC/eARC transmitter latency would remain similar to the previously described method, but measurement of ARC/eARC receiver latency would require per-user calibration of the software based on the results of the ARC/eARC transmitter latency test. For this ARC/eARC receiver latency, the offset between an HDMI audio extractor and the final soundbar/AVR would be used, subtracting the ARC/eARC transmitter latency to calculate the receiver latency.