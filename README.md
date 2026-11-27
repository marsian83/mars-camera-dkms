# mars-camera-dkms

Kernel drivers for the camera on Intel Lunar Lake laptops (IPU7), packaged as one DKMS
module set, `mars-camera`. Built for the Samsung Galaxy Book5 Pro (940XHA, OV02E10 sensor);
the psys driver serves any IPU7 machine.

The kernel's staging IPU7 driver captures raw Bayer frames. Turning them into a picture is
the IPU7's processing unit (psys), which needs Intel's driver and Intel's camera HAL.
Without it, libcamera does that work on the CPU and the picture comes out grainy and flat.

## What's here

| Folder | Module | What it is |
|---|---|---|
| `psys/` | `intel-ipu7-psys` | Intel's psys driver from [ipu7-drivers](https://github.com/intel/ipu7-drivers) 484d713, built against the staging driver's own headers (copied here; the headers package doesn't ship them). Intel's tree lays those structs out differently, and loading that build corrupts memory. |
| `bridge/` | `ipu-bridge` | The kernel's ipu-bridge, v7.3.4. |
| `sensor/` | `ov02e10` | The kernel's OV02E10 sensor driver. |

DKMS applies `patches/` at build time:

- `psys-staging-ipu7.patch` drops the two hooks the staging driver doesn't have: a lock it
  keeps itself, and debugfs at the root.
- `bridge-940xha-rotation.patch`: the 940XHA reports its sensor upright, so the driver is
  told it's rotated 180°, as the kernel already does for the 960QHA. A candidate for upstream.
- `sensor-ov02e10-frame-length.patch` writes the frame length as dummy lines (register
  0x05), as Intel's out-of-tree driver does. Mainline writes it to 0x35, which the sensor
  ignores, so the frame rate never drops below ~40 fps and exposure is capped at ~24 ms.
  Not yet verified on hardware.

## Kernels

`BUILD_EXCLUSIVE_KERNEL` in `dkms.conf` limits the build to 7.3. On any other kernel the
package doesn't build and the stock modules load. Widen the pattern only after checking the
copied headers against that kernel.

## Install

```sh
sudo cp -r . /usr/src/mars-camera-1
sudo dkms install mars-camera/1
```

Intel's userspace (ipu7-camera-bins, ipu7-camera-hal, icamerasrc) is still needed to use
psys.

## License

GPL-2.0, as the kernel code it is taken from. See [LICENSE](LICENSE).
