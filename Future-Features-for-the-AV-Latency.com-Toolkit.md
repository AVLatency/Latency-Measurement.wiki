The following list of features may be added to the AV Latency.com toolkit at some point in the future. These require time to develop and time to trial and error with new hardware. Please [let me know](https://avlatency.com/contact/) if you are interested in any of the following so I can dedicate time and effort into making them happen.

# Relative Audio Latency (Relative Bluetooth Audio Latency, etc.)
While it is difficult to accurately measure the audio latency of a Bluetooth device, it is relatively trivial to measure the audio latency of a Bluetooth device **relative** to the audio latency of another audio device, e.g. wired analog headphone output, of a Windows computer. While this is very different than an accurate audio latency measurement, it would be a useful and precise comparison that could be used in reviews of Bluetooth devices.

# HDMI FRL Support
[FRL](https://www.murideo.com/frl-data-rate-chart.html) is a new transport mode introduced in HDMI 2.1 that allows for bitrates higher than 18 Gbps and other new features. HDMI Audio Devices that are currently compatible with the AV Latency.com Toolkit only support the older TMDS transport mode.

When FRL HDMI Audio Extractors become commonly available, a new option may be supported. A currently available possibility is the [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/), which would allow for FRL measurements. A more expensive option could be the [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html). When available, the [WolfPack HDTVHDMX0016M1 (separate audio option)](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html) may be another suitable device.

# HDMI Dolby & DTS Support
An HDMI Audio Extractor that passes through encoded audio, but also decodes audio to its analog output would be suitable for use in measuring Dolby or DTS HDMI audio latency. The previously mentioned [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/), [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html), and [WolfPack HDTVHDMX0016M1 (separate audio option)](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html) may be capable of this.

# S/PDIF Dolby & DTS Support
It is possible that some S/PDIF audio devices are capable of outputting analog audio and multichannel-encoded S/PDIF audio at the same time. An example may be the [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html) or the [WolfPack HDTVHDMX0016M1](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html).

The [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/) would not be useful for measuring S/PDIF audio latency because of the combined S/PDIF and analog audio output; measuring S/PDIF audio latency requires output via both S/PDIF and analog at the same time.

# HDMI ARC/eARC Receiver Latency

[HDMI ARC or eARC Receiver Latency](https://avlatency.com/terminology/#hdmi-arc-or-earc-receiver-latency) can be easily calculated by subtracting [HDMI to ARC or eARC Latency](https://avlatency.com/terminology/#hdmi-to-arc-earc-or-s-pdif-latency) from HDMI [Audio Latency](https://avlatency.com/terminology/#audio-latency).

Alternatively, this audio latency could be directly measured by using a [Thenaudio ZONE-2 eARC Audio Processor](https://www.thenaudio.com/product/zone-2-earc-audio-processor/) as a reference device that would pass the ARC/eARC signal onto the DUT.