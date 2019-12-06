## BIOS and UEFI

In your VMConfig, **BIOSTYPE **var define what FIRMWARE use:

BIOSTYPE can be **BIOS**, **UEFI** or **SECURE**

**BIOS** is refer to $BIOS var in DATA/VMMgr_Devices

**UEFI** create an UEFI firmare

**SECURE** create an UEFI firmware with Secure Boot.

Depending of your implementation, you need to import keys:

1) load UefiShell.iso then reset your VM
2) At shell prompt, enter theses commands:

> FS0:

> FS0:\> EnrollDefaultKeys.efi

> FS0:\> reset
