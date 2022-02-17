The [HDV-MB01](http://www.hdcvt.com/index.php/product/des?id=176) is an HDMI audio extractor and re-embedder that makes use of the [GSCoolink GSV2002](http://www.gscoolink.com/en/h-nd-27.html). It is sold under different names such as the following:
* J-Tech Digital JTD18G-H5CH
* Monoprice Blackbird 24278
* OREI HDA-912

It can typically be purchased for approximately USD $35.

[<img src="research/devices/HDV-MB01/HDV-MB01.jpg" alt="HDV-MB01 rebrand comparison" width="600" />](research/devices/HDV-MB01/HDV-MB01.jpg)
[<img src="research/devices/HDV-MB01/HDV-MB01_chip.jpg" alt="HDV-MB01 GSCoolink GSV2002 chip" width="200" />](research/devices/HDV-MB01/HDV-MB01_chip.jpg)

# EDID Switch

This device has an EDID switch that can be moved to three positions. The leftmost position, typically labelled "TV", will pass through supported audio format information from the device that is connected to the HDMI output. The middle and rightmost positions, typically labelled "5 CH" or "bitstream" and "2 CH", will override the supported audio formats of the device that is connected to the HDMI output.

# Video Latency

With three HDV-MB01 devices daisy-chained, no measurable increase of video latency can be detected with the [Leo Bodnar 4K HDMI Video Signal Lag Tester](http://www.leobodnar.com/shop/index.php?main_page=product_info&products_id=317).

# Use as an HDMI Audio Extractor

The HDV-MB01 only supports LPCM audio formats and does not decode DTS or Dolby formats.
- 18 Gbps TMDS HDMI 2.0 device
- Supports 16 and 24 bit audio output up to 192 kHz
- Supports only 2 channel output via analog or S/PDIF output
- Supports up to at 7.1 channel HDMI audio output

## Output offsets

This device does not immediately repeat HDMI audio, but instead processes audio and re-embeds it in the HDMI stream, which results in a very consistent and extremely low time offset between analog, S/PDIF, and HDMI audio outputs.

HDMI audio output vs. analog audio output offset measurements can be found on the [HDMI Audio Reference Measurements](https://github.com/AVLatency/Latency-Measurement/wiki/HDMI-Audio-Reference-Measurements) page of this wiki and are also embedded in the measurement tools of the AV Latency.com toolkit.

S/PDIF vs analog output offset measurements can be found on the [S/PDIF Reference Measurements](https://github.com/AVLatency/Latency-Measurement/wiki/SPDIF-Reference-Measurements) page of this wiki and are also embedded in the S/PDIF Latency Measurement tool in the AV Latency.com toolkit.