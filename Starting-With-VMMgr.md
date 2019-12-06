# Starting With VMMgr

Before doing anything with this script, you need to understand the following:

By default, it is made for use in place, use:

**git clone https://github.com/uubufr/VMMgr**

then

**cd VMMgr**

If you have SELinux enabled, the qemu policy generally not allow qemu to use your home directory, so you must use a specific dir for the script.

You can also use:

**sudo ./VMMgr_Launcher install**

to install the script on your system. This will install the following files and dir:

**/usr/local/bin/VMMgr_Launcher**     The main program
**/usr/local/lib/**                    All file from VMMgr_Libs
**/var/lib/VMMGR/**                    All remain files and folders will be placed in this dir
**/etc/systemd/system/VMMgr_.target**
**/etc/systemd/system/VMMgr_.target.wants** default systemd target unit used later for start/stop your VMs

At uninstall:

**sudo VMMgr_Launcher uninstall**

All files will be removed, except:

**/etc/systemd/system** units and targets files are never deleted
**/var/lib/VMMGR/** the Database, DB backups, templates VM configs and Qemu configs are never deleted

Once you are ready, you can try to check requirement:

Now,

**VMMgr_Launcher check_system**

The script will inform you what is missing in your system in order you can use it

If all is ok, you can create your first VM, but not start it!

**VMMgr_Launcher create MY1rstVM Live**

At this stage, your VM is declared, and you will find a 