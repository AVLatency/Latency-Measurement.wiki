The [HDV-MB01](http://www.hdcvt.com/index.php/product/des?id=176) is an HDMI audio extractor that makes use of the [GSCoolink GSV2002](http://www.gscoolink.com/en/h-nd-27.html). It is sold under different names such as the following:
* J-Tech Digital JTD18G-H5CH
* Monoprice Blackbird 24278
* OREI HDA-912

It can typically be purchased for approximately USD $35.

<img src="research/devices/HDV-MB01/HDV-MB01.jpg" alt="HDV-MB01 rebrand comparison" height="800" />
<img src="research/devices/HDV-MB01/HDV-MB01_chip.jpg" alt="HDV-MB01 GSCoolink GSV2002 chip" height="200" />

# EDID Switch

This device has an EDID switch that can be moved to three positions. The leftmost position, typically labelled "TV", will pass through supported audio format information from the device that is connected to the HDMI output. The middle and rightmost positions, typically labelled "5 CH" or "bitstream" and "2 CH", will override the supported audio formats of the device that is connected to the HDMI output.

# Use as an HDMI Audio Extractor

The HDV-MB01 only supports LPCM audio formats and does not decode DTS or Dolby formats. It is an HDMI 2.0 device.

## Consistency of Latency

Tests have been performed using the [TwoDacConsistencyLogger](https://github.com/AVLatency/Latency-Measurement/wiki/TwoDacConsistencyLogger) to measure how consistent the latency of this device is compared to the latency of a number of HDMI sink devices. Results can be found here:

**[HDV-MB01 HDMI Audio Extractor Latency Consistency Test Results](research/devices/HDV-MB01/TwoDacConsistencyLogger_HDV-MB01_HDMI-Extractor.zip)**

This test demonstrated that the latency difference between the HDV-MB01 and an HDMI sink device was most consistent when the HDMI sink device was a Marantz NR1711 AVR. (See HDV-MB01/Marantz NR1711 - Pure Direct 7.1/Summary.csv inside of the results zip file.) The latency difference between the two devices was most affected by the sample rate of the audio format and was not notably affected by video format.

The latency difference typically varied by a maximum of 0.4 ms for a given audio format. In 4 out of 10825 measurements a 1.6 ms variance was recorded. These 4 outliers were in the following two formats: 2ch-44100Hz-16bit-PCM-(NoChMask)_3840x2160-60.000Hz-8-RGB-SDR and 2ch-44100Hz-24bit-PCM-(NoChMask)_3840x2160-60.000Hz-8-RGB-SDR.