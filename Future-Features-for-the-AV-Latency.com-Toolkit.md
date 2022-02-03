The following list of features may be added to the AV Latency.com toolkit at some point in the future. These require time to develop and time to trial and error with new hardware. Please [let me know](https://avlatency.com/contact/) if you are interested in any of the following so I can dedicate time and effort into making them happen.

# Relative Audio Latency (Relative Bluetooth Audio Latency, etc.)
While it is difficult to accurately measure the audio latency of a Bluetooth device, it is relatively trivial to measure the audio latency of a Bluetooth device **relative** to the audio latency of another audio device, e.g. wired analog headphone output, of a Windows computer. While this is very different than an accurate audio latency measurement, it would be a useful and precise comparison that could be used in reviews of Bluetooth devices.

# HDMI ARC and eARC Support

## 1) ARC/eARC Transmit Latency
This latency is the audio latency introduced by the ARC/eARC transmitter, such as a TV.

To measure this an ARC/eARC DAC such as [this one](https://www.amazon.com/CAMWAY-Digital-Converter-Extractor-Channel/dp/B088JX61XF/ref=sr_1_1?crid=41H9FR7WNV5I&keywords=CAMWAY+Digital+to+Analog+Audio+Converter%2CHDMI+ARC&qid=1643646542&sprefix=camway+digital+to+analog+audio+converter%2Chdmi+arc+%2Caps%2C137&sr=8-1) would be connected to the ARC/eARC output of the TV. An HDMI audio extractor, like the [HDV-MB01](https://github.com/AVLatency/Latency-Measurement/wiki/HDV-MB01), would be placed between the source computer and the TV. The offset between analog audio of the ARC/eARC DAC and the HDMI audio extractor would be used to calculate the HDMI ARC/eARC transmit latency.

## 2) ARC/eARC Receive Latency

This latency is the audio latency introduced by the ARC/eARC signal being turned into final sound presentation by a soundbar or AVR.

This audio latency could be measured and calculated by using a [Thenaudio ZONE-2 eARC Audio Processor](https://www.thenaudio.com/product/zone-2-earc-audio-processor/) as a reference device that would pass the ARC/eARC signal onto the DUT. This would enable measuring and calculating audio latency similar to the method used for HDMI audio latency.

Alternatively, the ARC/eARC transmit latency measurement and HDMI audio latency measurement could be used to manually calculate the ARC/eARC receive latency.

# HDMI FRL Support
[FRL](https://www.murideo.com/frl-data-rate-chart.html) is a new transport mode introduced in HDMI 2.1 that allows for bitrates higher than 18 Gbps and other new features. HDMI Audio Devices that are currently compatible with the AV Latency.com Toolkit only support the older TMDS transport mode.

When FRL HDMI Audio Extractors become commonly available, a new option may be supported. A currently available possibility is the [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/), which would allow for FRL measurements. A more expensive option could be the [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html). When available, the [WolfPack HDTVHDMX0016M1 (separate audio option)](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html) may be another suitable device.

# HDMI Dolby & DTS Support
An HDMI Audio Extractor that passes through encoded audio, but also decodes audio to its analog output would be suitable for use in measuring Dolby or DTS HDMI audio latency. The previously mentioned [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/), [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html), and [WolfPack HDTVHDMX0016M1 (separate audio option)](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html) may be capable of this.

# S/PDIF Dolby & DTS Support
It is possible that some S/PDIF audio devices are capable of outputting analog audio and multichannel-encoded S/PDIF audio at the same time with a constant offset between both. And example may be the [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html) or the [WolfPack HDTVHDMX0016M1](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html).

The [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/) would not be useful for measuring S/PDIF audio latency because of the combined S/PDIF and analog audio output; measuring S/PDIF audio latency requires output via both S/PDIF and analog at the same time.

# HDMI to S/PDIF Transmit Latency
This latency is the audio latency introduced by the S/PDIF transmitter when provided an HDMI audio signal, such as the S/PDIF output on a TV.
