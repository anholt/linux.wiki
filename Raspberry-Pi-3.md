Raspberry Pi 3 support landed in kernel 4.8.

The changes to the defconfig didn't land in 4.8, so you'll need to turn on the BCM2835 drivers in menuconfig.

Upstream linux plans on only supporting arm64 mode on arm64 hardware.  Given that arm64 supports 32-bit userspace, this should be fine from Raspberry Pi's perspective.

## Hardware support

### Graphics

VC4 support is present, but HDMI won't see the monitor as connected due to the needing the HDMI HPD pin on the GPIO expander.  You can hack around this by returning connected from `vc4_hdmi.c` or we could fix the driver to use EDID-based connection probing when no HPD line is configured.

### SDHOST 

The new SDHOST adapter has been submitted to the kernel list a couple of times, but needs rework for feedback that happened.

### Wifi

We need the SDHOST driver, then wifi should be fine.

### Bluetooth

This should be supported, but is not tested upstream currently.

### GPIO expander

We could probably write a driver that uses the firmware's GET_GPIO_STATE/SET_GPIO_STATE on pins 128-135 to support the pins (notably HDMI HPD)
