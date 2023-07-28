The following list of features may be added to the AV Latency.com toolkit at some point in the future. These require time to develop and time to trial and error with new hardware. Please [let me know](https://avlatency.com/contact/) if you are interested in any of the following so I can dedicate time and effort into making them happen.

# HDMI FRL Support
[FRL](https://www.murideo.com/frl-data-rate-chart.html) is a new transport mode introduced in HDMI 2.1 that allows for bitrates higher than 18 Gbps and other new features. HDMI Audio Devices that are currently verified to give accurate results with the AV Latency.com Toolkit only support the older TMDS transport mode.

When FRL HDMI Audio Extractors become commonly available, a new option may be supported. A currently available possibility is the [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/), which would allow for FRL measurements. A more expensive option could be the [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html). When available, the [WolfPack HDTVHDMX0016M1 (separate audio option)](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html) may be another suitable device.

# HDMI Dolby & DTS Support
Dolby and DTS encoding may be supported by using your Windows computer to output encoded audio to HDMI. At the suggestion of RTINGS.com, this signal could be sent to an HDMI splitter that would output to a reference device setup and the Device Under Test (DUT). The AV Latency.com Toolkit could measure the offset between the reference setup and the DUT and compensate for the known latency of the reference setup.

# S/PDIF Dolby & DTS Support
It is possible that some S/PDIF audio devices are capable of outputting analog audio and multichannel-encoded S/PDIF audio at the same time. An example may be the [AVPro Edge AC-MX-42x 4x2](https://www.avproedge.com/ac-mx-42x.html) or the [WolfPack HDTVHDMX0016M1](https://www.hdtvsupply.com/8k-4x2-hdmi-matrix-switcher.html).

The [HDFury 8K VRROOM](https://hdfury.com/product/8k-vrroom-40gbps/) would not be useful for measuring S/PDIF audio latency because of the combined S/PDIF and analog audio output; measuring S/PDIF audio latency requires output via both S/PDIF and analog at the same time.