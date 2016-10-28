## HDMI

HDMI display output is supported.  Audio output works in the downstream tree through the VCHIQ audio driver that manages HDMI audio from the firmware side.  There is a [drm-vc4-hdmi-audio](https://github.com/anholt/linux/tree/drm-vc4-hdmi-audio) branch working toward enabling open source support for HDMI audio.

Power management is not supported (all clocks and the power domain are on continuously starting from boot).

TV underscan compensation is not currently supported.  The current workaround is to ensure that the TV's underscan mode is disabled (which improves image quality).

## DSI

Raspberry Pi supports only the [official](https://www.adafruit.com/product/2718) DSI panel.  While DSI is a standard, connectors are not standard, and this panel is the only one with appropriate cabling.

DSI is supported in the downstream 4.4 tree in a limited fashion.  Power management is not supported, so the display and its backlight is kept on continuously and the HVS is used to implement screen blanking.

DSI is not supported in the upstream kernel tree due to the hackish nature of the current DSI support.

## DPI

DPI is fully supported, including power management.  Each panel needs individual support in the kernel, since panels typically have custom backlight control or power lines.

One panel, the Adafruit 7" DPI panel, is supported in the upstream tree.  It can be enabled with a patch to the device tree, as in [this commit](https://github.com/anholt/linux/commit/9973c862fc07d5003c6be1245fd5f7eebdd5e838)

## VEC (Composite TV out)

VEC is not supported.  The bcm2835-cprman driver supports the clock, and the VC4 driver support just needs to be written.

## SPI-attached panels

SPI panels won't be directly controlled by the VC4 driver, since they're driven by the SPI bus that's quite separate from the display pipeline.

See [Noralf Tronnes's work](https://lwn.net/Articles/680276/) for support for these panels.  However, we may want to build support for doing HVS scanout to a buffer so that SPI can DMA out of that to the panel.  Depending on the SPI protocol, we may even be able to use the direct HVS DMA support.
