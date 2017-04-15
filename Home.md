# Building NXP/Freescale release for Yocto

- Download the i.MX6 Yocto Project User's Guide from NXP.

At the time of writing this is in fsl-yocto-L4.1.15_2.0.0-ga

ref: http://www.nxp.com/products/automotive-products/microcontrollers-and-processors/arm-mcus-and-mpus/i.mx-application-processors/i.mx-6-processors/i.mx-6quad-processors-high-performance-3d-graphics-hd-video-arm-cortex-a9-core:i.MX6Q?tab=Documentation_Tab

- Follow the instructions from section 3.1 - 4 to initialise and synchronise the repo

- Setup a build directory

We're currently basing off the X11 distro and building for solo/dl

`DISTRO=fsl-imx-x11 MACHINE=imx6solosabresd source fsl-setup-release.sh -b fsl-imx-x11`

- Add custom configuration to local.conf [tbd]

- Add extra layers [tbd]

-- Add meta-mono [tbd]

-- Add project apps [tbd]

- Build release image for SD card

`bitbake fsl-image-qt5`

- Build package-index

- Synchronise to server

