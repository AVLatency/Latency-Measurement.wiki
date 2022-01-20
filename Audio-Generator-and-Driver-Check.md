The "Audio Generator and Driver Check" tool outputs audio test patterns using the same method as other AV Latency.com tools.

To accurately measure audio latency, is critically important that your audio driver correctly switches the output signal format. This tool has been used to verify the behaviour of NVIDIA and Intel HDMI audio drivers to ensure the HDMI Latency measurement tools work correctly.

The latest release can be downloaded as a part of the "AV Latency.com Toolkit" found on the [Releases](https://github.com/AVLatency/Latency-Measurement/releases) page.

<img src="images/Audio-Driver-Check.png" alt="Screenshot of the Audio Driver Check tool" />

# Additional Notes

This tool, along with all other AV Latency.com tools, use WASAPI exclusive mode to control the audio endpoint's output signal format.

An HDMI signal analyzer, such as [this one](https://www.a-neuvideo.com/shop/product_info.php?products_id=124), can be used to verify an HDMI audio driver's behavior.