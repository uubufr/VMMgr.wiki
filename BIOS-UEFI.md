## BIOS and UEFI

BIOSTYPE can be **BIOS**, **UEFI** or **SECURE**

**BIOS** is refer to $BIOS var in DATA/VMMgr_Devices

**UEFI** create an UEFI firmare

**SECURE** create an UEFI firmware with Secure Boot. In order to initialize properly Secure Boot, the first time the VM is launched, the script load UefiShell.iso then reset and launch remote-viewer with spice on vnc depending on what is enabled on the config. At this step simply enter theses commands:

> FS0:

> FS0:\> EnrollDefaultKeys.efi

> FS0:\> reset