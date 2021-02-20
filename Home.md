Welcome to the android_device_samsung_gta2slte wiki!

# Several Important Items

## Mounting stock images to get files
1. Use `simg2img` to convert stock image into raw image.
> simg2img system.img.ext4 system.raw.img

2. Mounting image with `mount`.
> mkdir /mounted
> sudo mount -o loop system.raw.img /mounted

# Compiling a Custom Kernel

## Obtaining the Source Code
Obtain the source code from hardware manufacturer

## Defconfig
This is what will be used when compiling the kernel to specify which modules will be built.

