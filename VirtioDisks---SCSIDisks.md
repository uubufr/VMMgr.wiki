## Virtio Disks:

Step 1: To create virtio disks, you need to specify at least one iothread:

**IOTHREADS=1**

When more than 1 thread is specified, devices are balanced over threads. Ex: with 2 iothreads and 4 virtio disk, disk1 on iothread 1, disk2 on iothread 2, disk3 on iothread 1, and disk4 on iothread 2.

Step 2: you need to specify path where you want to create disks
You can specify Directory in 3 way:

**DISKPATH="/data/$NAME"**
Here, we have only one directory, all disks will be created here

**DISKPATH="share:/data/$NAME:/mnt/Disks/"**
Here, we balance disks over each folder, 1st disk on /data/$NAME, 2nd on /mnt/Disks, 3rt on /data/$NAME, etc.
"share:" keyword is optional

**DISKPATH="order:/data/$NAME:/mnt/Disks/"**
order mean while there is enough space on /data/$NAME, disk will be created on /data/$NAME, then we use /mnt/Disks.
It just check volume space minus disk size (for exemple, you want to create a 8G disk, if /data/$NAME have 7G space left, it will not create it, event qemu-img create without preallocation)

Step 3: Add disks
**Virtio_Disk[0]="1 8G $DISKPATH" <TPL>**
Virtio_Disk is a bash Array, so start at index 0. You have 3 needed items: Number of disks, size of disks (must be in G 'gigabyte', 'G' must be present), and the PATH. A last optional item is the disk template (found in DATA/VMMgr_VirtioDisk).

So you can declare disks like this:

> IOTHREADS=4

> DISKPATH="/srv/$NAME"

> Virtio_Disk[0]="1 8G $DISKPATH"      # First Disk will have 8G

> DISKPATH="share:/DATA1/VM/$NAME/:/DATA2/VM/$NAME:/DATA3/VM/$NAME"

> Virtio_Disk[1]="4 10G $DISKPATH HDCOWW"      # Next 4 disks, size 10G, HDCOWW is better for write ops

> DISKPATH="order:/DATA4/VM/$NAME/:/DATA5/VM/$NAME:/DATA6/VM/$NAME"

> Virtio_Disk[1]="96 2G $DISKPATH SSDCOW"      # Next 96 Disks, size 2G

Step 4: Customize Template

You can create or change params in **DATA/VMMgr_VirtioDisk**, for each template, you must create a VAR name for -drive parameter, and a VAR_IMG for qemu-img options. Example:

> MYHDTPL="format=qcow2,if=none,cache=directsync,aio=threads"

> MYHDTPL_IMG="-f qcow2 -o cluster_size=128k,preallocation"

**NOTE**: Size of Disk must end with 'G' (gigabyte)
All disks are created using the same args for qemu-img. If you want to customize qemu-img command, you'll find it in the function Set_Disks on file **VMMgr_Libs/VMMgr_Disks**

**NOTE2**: Device template default is SSDCOW, best for ssd and globally good performance with qcow2 format, but you can change it in function Set_Disks in **VMMgr_Libs/VMMgr_Disks**


***

## SCSI Disks

Scsi Disks is similar except we don't use template (for short, I have hardcoded SSDCOW template). iothreads are not used

> DISKPATH="order:/DATA4/VM/$NAME/:/DATA5/VM/$NAME:/DATA6/VM/$NAME"

> Scsi_Disk[0]="8 20G $DISKPATH"

> Scsi_Disk[1]"2 100G $DISKPATH"