# RealSense Setup
Jetson Nano originally has some problem recognizing hid devices on RealSense, we need to rebuild the kernel to enable this.
Refer to [this github comment](https://github.com/IntelRealSense/librealsense/issues/3759#issuecomment-485263506) and [the official L4T guide](https://docs.nvidia.com/jetson/l4t/index.html#page/Tegra%2520Linux%2520Driver%2520Package%2520Development%2520Guide%2Fdebugging_kgdb.html):

> Package dependencies: `libhidapi-libusb0 libturbojpeg libncurses5-dev`
> 1. Go to the L4T download page and download the [BSP Sources](https://developer.nvidia.com/embedded/dlc/l4t-sources-32-1-jetson-nano) for the Nano.
> 2. Untar the sources with `sudo tar -vxjf [name of downloaded file`
> 3. `cd public_sources` then `tar -vxjf kernel_src.tbz2`
> 4. `cd kernel/kernel4.9` and `zcat /proc/config.gz > .config` and `cp /lib/firmware/tegra21x_xusb_firmware ./firmware/`
> 5. `make menuconfig` and enable HID_SENSOR_ACCEL_3D and HID_SENSOR_GYRO_3D under _device drivers -> Industrial I/O (IIO) -> digital gyroscopes / accelerometers_ These are needed by 435i
> 6. Apply HID patch patch -p1 < [librealsense cloned repo directory]/scripts/realsense-hid-ubuntu-xenial-Ubuntu-hwe-4.8.0-58.63_16.04.1.patch
> 7. `make -j$(nproc)`. Recommend doing this from terminal over SSH as it will lock up GUI.
> 8. `sudo make modules_install`
> 9. `sudo mv /boot/Image /boot/Image-original` and `cp ./arch/arm64/boot/Image /boot/Image`
> 10. Do a reboot and verify system loads.
> 11. Build realsense library and install. Verify device detected with rs-enumerate-devices then use rs-data-collect to collect some data. Library was built with options -DHWM_OVER_XU=true -DBUILD_GRAPHICAL_EXAMPLES=false
