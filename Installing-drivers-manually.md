_For using Qualcomm's ARM64 UEFI firmware (Hapanero only), please go to [Getting Started on Hapanero (Qualcomm UEFI)](https://github.com/WOA-Project/MSM8994-8992-NT-ARM64-Drivers/wiki/Getting-started-on-Hapanero-(Qualcomm-UEFI))_

_%drive% corresponds to the drive letter of the main OS partition used for installing Windows 10 on the phone's eMMC._

## SoC-specific drivers:

### Snapdragon 810 (MSM8994):

`dism /Image:%drive% /Add-Driver /Driver:msm8992-8994 /Driver:msm8994 /Recurse`

### Snapdragon 808 (MSM8992):

`dism /Image:%drive% /Add-Driver /Driver:msm8992-8994 /Driver:msm8992 /Recurse`

## Device-specific drivers:
`cd configurations`

### Hapanero EB2 running Lumia950XlPkg:
`dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Hapanero /Driver:bootloader-dual /Driver:specifics-mmo /Driver:touch-hapanero /Driver:soc-final /Driver:oeminfo-hapaneroeb2 /Driver:graphics-hapanero /Driver:specifics-hapanero /Driver:nfc-mmo /Recurse`

### Lumia 950 XL Single SIM running Lumia950XlPkg:
`dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Cityman /Driver:bootloader-dual /Driver:specifics-mmo /Driver:touch-lumia950 /Driver:soc-final /Driver:oeminfo-citymanss /Driver:display-oled /Driver:graphics-cityman /Driver:specifics-cityman /Driver:nfc-mmo /Recurse`

### Lumia 950 XL Dual SIM running Lumia950XlPkg:
`dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Cityman /Driver:bootloader-dual /Driver:specifics-mmo /Driver:touch-lumia950 /Driver:soc-final /Driver:oeminfo-citymands /Driver:display-oled /Driver:graphics-cityman /Driver:specifics-cityman /Driver:nfc-mmo /Recurse`

### Lumia 950 Single SIM running Lumia950XlPkg:
`dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Talkman /Driver:bootloader-dual /Driver:specifics-mmo /Driver:touch-lumia950 /Driver:soc-final /Driver:oeminfo-talkmanss /Driver:display-oled /Driver:graphics-talkman /Driver:specifics-talkman /Driver:nfc-mmo /Recurse`

### Lumia 950 Dual SIM running Lumia950XlPkg:
`dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Talkman /Driver:bootloader-dual /Driver:specifics-mmo /Driver:touch-lumia950 /Driver:soc-final /Driver:oeminfo-talkmands /Driver:display-oled /Driver:graphics-talkman /Driver:specifics-talkman /Driver:nfc-mmo /Recurse`