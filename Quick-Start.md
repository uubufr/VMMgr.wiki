Quick Start

Download it with:
git clone https://github.com/uubufr/VMMgr

cp the main config file out of this dir, so you can later download again VMMgr
cp VMMgr_.conf /usr/local/etc/

Then:
chmod u+x VMMgr_Launcher

First, open VMMgr_.conf and set **VMMGR_PATH** with VMMgr folder

Next, you can create your first VM, with a template like 'linux-base':

./VMMgr_Laucher create MyVM linux-base

You can then customize your profile:
vi VM_CONFIG/MyVM.conf

Adding new disk:


Adding network device

Adding Spice:

Adding Telnet


Then start your VM:

./VMMgr_Launcher start MyVM

You can 