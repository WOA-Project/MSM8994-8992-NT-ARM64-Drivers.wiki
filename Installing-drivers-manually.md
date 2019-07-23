_For using Qualcomm's ARM64 UEFI firmware (Hapanero only), please go to [Getting Started on Hapanero (Qualcomm UEFI)](https://github.com/WOA-Project/MSM8994-8992-NT-ARM64-Drivers/wiki/Getting-started-on-Hapanero-(Qualcomm-UEFI))_

_%drive% corresponds to the drive letter of the main OS partition used for installing Windows 10 on the phone's eMMC._

## SoC-specific drivers:

### Snapdragon 810 (MSM8994):

`dism /Image:%drive% /Add-Driver /Driver:msm8992-8994 /Driver:msm8994 /Recurse`

### Snapdragon 808 (MSM8992):

`dism /Image:%drive% /Add-Driver /Driver:msm8992-8994 /Driver:msm8992 /Recurse`

## Desktop-specific drivers (Windows 10 Desktop editions):

`dism /Image:%drive% /Add-Driver /Driver:support-desktop /Recurse`

## Device-specific drivers:
`cd configurations`

### Hapanero EB2 running Lumia950XlPkg:
`dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Hapanero /Driver:bootloader-dual /Driver:specifics-mmo /Driver:soc-final /Driver:graphics-hapanero /Driver:specifics-hapanero /Recurse`

### Lumia 950 XL running Lumia950XlPkg:
`dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Cityman /Driver:bootloader-dual /Driver:specifics-mmo /Driver:soc-final /Driver:display-oled /Driver:graphics-cityman /Driver:specifics-cityman /Recurse`

### Lumia 950 running Lumia950XlPkg:
`dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Talkman /Driver:bootloader-dual /Driver:specifics-mmo /Driver:soc-final /Driver:display-oled /Driver:graphics-talkman /Driver:specifics-talkman /Recurse`