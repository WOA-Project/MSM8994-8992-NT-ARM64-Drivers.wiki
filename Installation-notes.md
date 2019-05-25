## Installation notes

_%drive% corresponds to the drive letter of the main OS partition used for installing Windows 10 on the phone's eMMC._

### Hapanero EB0.5/1.x running QcomPkg:
dism /Image:%drive% /Add-Driver /Driver:battmngr-acpi /Driver:bootloader-single /Driver:specifics-mmo /Driver:touch-hapanero /Driver:soc-prerelease /Driver:oeminfo-hapaneroeb1 /Driver:specifics-hapanero /Recurse

### Hapanero EB2 running QcomPkg:
dism /Image:%drive% /Add-Driver /Driver:battmngr-acpi /Driver:bootloader-single /Driver:specifics-mmo /Driver:touch-hapanero /Driver:soc-final /Driver:oeminfo-hapaneroeb2 /Driver:specifics-hapanero /Recurse

### Hapanero EB2 running Lumia950XlPkg:
dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Hapanero /Driver:bootloader-dual /Driver:specifics-mmo /Driver:touch-hapanero /Driver:soc-final /Driver:oeminfo-hapaneroeb2 /Driver:graphics-hapanero /Driver:specifics-hapanero /Recurse

### Lumia 950 XL Single SIM running Lumia950XlPkg:
dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Cityman /Driver:bootloader-dual /Driver:specifics-mmo /Driver:touch-lumia950 /Driver:soc-final /Driver:oeminfo-citymanss /Driver:display-oled /Driver:graphics-cityman /Driver:specifics-cityman /Recurse

### Lumia 950 XL Dual SIM running Lumia950XlPkg:
dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Cityman /Driver:bootloader-dual /Driver:specifics-mmo /Driver:touch-lumia950 /Driver:soc-final /Driver:oeminfo-citymands /Driver:display-oled /Driver:graphics-cityman /Driver:specifics-cityman /Recurse

### Lumia 950 Single SIM running Lumia950XlPkg:
dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Talkman /Driver:bootloader-dual /Driver:specifics-mmo /Driver:touch-lumia950 /Driver:soc-final /Driver:oeminfo-talkmanss /Driver:display-oled /Driver:graphics-talkman /Driver:specifics-talkman /Recurse

### Lumia 950 Dual SIM running Lumia950XlPkg:
dism /Image:%drive% /Add-Driver /Driver:battmngr-registry\Talkman /Driver:bootloader-dual /Driver:specifics-mmo /Driver:touch-lumia950 /Driver:soc-final /Driver:oeminfo-talkmands /Driver:display-oled /Driver:graphics-talkman /Driver:specifics-talkman /Recurse