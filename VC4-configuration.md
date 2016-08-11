## config.txt

In the upstream kernel, graphics is already enabled in the device tree.

In the downstream kernel tree, you need one config.txt line to enable the driver's nodes in the device tree:

    dtoverlay=vc4-kms-v3d

The VC4 graphics driver does not use any other config.txt entries for its configuration.  It also doesn't use any of the memory reserved by the firmware under the `gpu_mem` configuration option, so keeping `gpu_mem` low will give Linux more space, including space for actual GPU operation.

## Console resolution

The fbdev-style DRM console can have its boot-time resolution configured by adding a [video= kernel parameter](https://github.com/anholt/linux/blob/rpi-4.4.y/Documentation/fb/modedb.txt)

For example:

    video=HDMI-1:1024x768M@60m

## Screen rotation

There is no support for configuring console rotation at boot with the video= parameter.  This should be added.

X screens can be rotated with a command like:

    xrandr --output HDMI-1 --rotate right
