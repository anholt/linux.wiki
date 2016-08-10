VC4's HVS is a very flexible display engine, supporting effectively arbitrary numbers of planes on the screen, limited only by display bandwidth and scratch memory space.

## Formats

RGB, ARGB, YUV/YVU422, YUV/YVU420, NV12, and NV16 are all supported.  planes are composited in order, so higher-numbered planes are on top.  No clipping is performed, so setting the src_w/src_h on them when they are partially occluded by opaque planes will reduce memory bandwidth.

The video decode engine's custom format is supported in hardware, but not supported by the driver currently.

## Scaling

H/V scaling is supported.  Scaling down uses a trapezoidal filter, while scaling up uses the Mitchell/Netravali B=1/3, C=1/3 filter.  There may be room for improvement in filter choice at various sizes.

## Rotation

Rotation is supported in hardware through X/Y flips of individual planes.  It is not supported in the vc4 driver yet.

## Plane count

Currently 8 planes are supported, though the number is arbitrary.  As we increase plane count, we may run into bandwidth limits in the hardware, which are not currently accounted for in atomic_check().
