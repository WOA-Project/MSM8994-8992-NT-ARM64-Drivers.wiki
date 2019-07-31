# 1.Remove the old windows phone partition 
Delete the last five partition using disk management (partition 35 36 37 38 39)
# 2.Configure EFIESP
Assign a drive letter to EFIESP partition via Computer Management and place UEFI.elf and BootShim.efi at the root of EFIESP (you can find UEFI.elf here:https://github.com/WOA-Project/Lumia950XLPkg/releases and BootShim.efi here:https://github.com/imbushuo/boot-shim/releases)

and then go to EFIESP\EFI\Microsoft\boot and open a cmd windows there as admin and type the following command:

bcdedit /store BCD /create {18846b2c-4e4f-4504-9fcd-519f59901941} /application BOOTAPP /d "BootShim"

bcdedit /store BCD /set {18846b2c-4e4f-4504-9fcd-519f59901941} nointegritychecks on

bcdedit /store BCD /set {18846b2c-4e4f-4504-9fcd-519f59901941} device partition=<drive letter of EFIESP>

bcdedit /store BCD /set {18846b2c-4e4f-4504-9fcd-519f59901941} path \BootShim.efi

bcdedit /store BCD /default {18846b2c-4e4f-4504-9fcd-519f59901941}
# 3.Creat partition
Create a 100mb FAT32 Partition and a NTFS Partition in the rest of the space
# 4.Install Windows 10 arm64
Apply install.wim to the NTFS Partition using DISM with the following command: DISM /Apply-Image /ImageFile:E:\sources\install.wim /ApplyDir:D: /Index:1
# 5.Set up boot and configure the 100mb FAT32 Partition
bcdboot <drive letter of woa ntfs part>\windows /s <drive letter of fat32 100mb part> /f UEFI

