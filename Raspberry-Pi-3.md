Raspberry Pi 3 support landed in kernel 4.8, and the corresponding defconfig changes in 4.9.

Currently Linux only supports 64-bit mode on the Pi 3, though many have had luck by [using the 32-bit devicetree file](http://www.spinics.net/lists/devicetree/msg159675.html).  

## Hardware support

### Graphics

VC4 support is present, but the HDMI HPD pin has been moved to the GPIO expander, which isn't yet supported.  There is a [patch series](http://www.gossamer-threads.com/lists/linux/kernel/2532500) in to add a driver for the GPIO, which needs to be updated for the DT changes.  Until then, we use EDID-based connection detection, which should work, but at the cost of i2c error messages in dmesg if HDMI isn't connected.

### SDHOST 

The new SDHOST adapter has been submitted to the kernel list a couple of times, but needs rework for feedback that happened.

### Wifi

We need the SDHOST driver, then wifi should be fine.

### Bluetooth

This should be supported, but is not tested upstream currently.

### VCHI

The VCHI driver in staging doesn't have 32-bit compatibility for its ioctls, so in aarch64 mode the vcdbg binary won't work correctly.