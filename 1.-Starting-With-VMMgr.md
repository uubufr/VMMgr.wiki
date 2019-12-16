# Starting With VMMgr

## Some explainations

This script use templates, found in **Templates** folder. When you create a VM, a copy of the choosen template is made in **VM_CONFIGS** folder, named by your vm name. This file is refered as the "_vmconfig_" in this doc. The first time a VM is launched, a qemu config (using writeconfig qemu option) is made in **QEMU_CONFIGS** folder. This is refered as the "_qemuconfig_" in this doc.

**Note**: By default, qemu-config file is used when a vm is started (if it exists)

## Before doing anything with this script, you must follow theses steps:

## 1) Installation

By default, you can simply clone the project, and use it in place:

**git clone https://github.com/uubufr/VMMgr**

then

**cd VMMgr &&  chmod u+x VMMgr_Launcher**

If you have **SELinux** enabled, the qemu policy generally not allow qemu to use your home directory, you must use another specific dir for the script. You can also use:

**sudo ./VMMgr_Launcher install**

to install the script on your system. You will find details about what is installed here: install-uninstall 

## 2) Check Requirements

Once you are ready, you can try to check requirement:

**VMMgr_Launcher check_system**

The script will inform you what is missing in your system in order you can start using it.

### 3) Configure

Now, you will have to configure it: the file VMMgr_.conf is the main config file. You must ensure the following variable are set correctly:

> VMMGR_ISO_PATH=$VMMGR_PATH/ISO

this VAR should be changed depending where are your ISO files

### 4) Create your first VM

If all is ok, you can create your first VM, but not start it! For this first VM, we will create a vm for a live system, no disks, and no iso (qemu will download it at run time)

**VMMgr_Launcher create MY1stVM Live**

Now, your VM is declared, and you will find a vmconfig in VM_CONFIGS

### 5) Start your VM

Simply start your VM with

**VMMgr_Launcher start MY1stVM**

Check status with:

**VMMgr_Launcher status MY1stVM**

Connect to your VM using:

**VMMgr_Launcher connect MY1stVM vnc**

### 6) Stop your VM

Stop your VM using:

**VMMgr_Launcher stop MY1stVM**

in case your VM don't stop, you can force with:

**VMMgr_Launcher kill MY1stVM**

### 7) Delete your VM

Now delete your VM:

**VMMGR_Launcher delete MY1stVM all**

### 8) The next step

If all is ok at this step, you can now try to create a vm using stress template: this template create a VM using 4 HD, 2 netdev, spice and vnc in secure mode, uefi secureboot, in a group Test.

This template is made to test if 