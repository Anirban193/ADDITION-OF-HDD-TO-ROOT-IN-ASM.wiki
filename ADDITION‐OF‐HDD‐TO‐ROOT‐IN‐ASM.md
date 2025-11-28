
 ADDITION-OF-HDD-TO-ROOT-IN-ASM 

 ABRT has detected 1 problem(s). For more info run: abrt-cli list --since 1763746259
[root@localhost ~]# df -h
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G     0  1.8G   0% /dev/shm
tmpfs                1.8G  9.5M  1.8G   1% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   38G   23G   15G  62% /
/dev/sda1           1014M  349M  666M  35% /boot
/dev/mapper/ol-home   19G   45M   19G   1% /home
SOFTWARE1            244G  221G   23G  91% /media/sf_SOFTWARE1
SOFTWARE2            244G  221G   23G  91% /media/sf_SOFTWARE2
tmpfs                363M   24K  363M   1% /run/user/0
/dev/sr0              59M   59M     0 100% /run/media/root/VBox_GAs_7.1.12
[root@localhost ~]# fdisk -l

Disk /dev/sdb: 53.7 GB, 53687091200 bytes, 104857600 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x5544238d

   Device Boot      Start         End      Blocks   Id  System
/dev/sdb1            2048    48830463    24414208   83  Linux
/dev/sdb2        48830464   104857599    28013568   83  Linux

Disk /dev/sda: 64.4 GB, 64424509440 bytes, 125829120 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x000b95e8

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1   *        2048     2099199     1048576   83  Linux
/dev/sda2         2099200   125829119    61864960   8e  Linux LVM

Disk /dev/sdc: 32.2 GB, 32212254720 bytes, 62914560 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/ol-root: 39.8 GB, 39766196224 bytes, 77668352 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/ol-swap: 4160 MB, 4160749568 bytes, 8126464 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/ol-home: 19.4 GB, 19415433216 bytes, 37920768 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

[root@localhost ~]# fdisk /dev/sdc
Welcome to fdisk (util-linux 2.23.2).

Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table
Building a new DOS disklabel with disk identifier 0xcb2adc47.

Command (m for help): n
Partition type:
   p   primary (0 primary, 0 extended, 4 free)
   e   extended
Select (default p): 
Using default response p
Partition number (1-4, default 1): 
First sector (2048-62914559, default 2048): 
Using default value 2048
Last sector, +sectors or +size{K,M,G} (2048-62914559, default 62914559): 
Using default value 62914559
Partition 1 of type Linux and of size 30 GiB is set

Command (m for help): w
The partition table has been altered!

Calling ioctl() to re-read partition table.
Syncing disks.
[root@localhost ~]# lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sdb           8:16   0   50G  0 disk 
├─sdb2        8:18   0 26.7G  0 part 
└─sdb1        8:17   0 23.3G  0 part 
sr0          11:0    1 58.5M  0 rom  /run/media/root/VBox_GAs_7.1.12
sdc           8:32   0   30G  0 disk 
└─sdc1        8:33   0   30G  0 part 
sda           8:0    0   60G  0 disk 
├─sda2        8:2    0   59G  0 part 
│ ├─ol-swap 252:1    0  3.9G  0 lvm  [SWAP]
│ ├─ol-home 252:2    0 18.1G  0 lvm  /home
│ └─ol-root 252:0    0   37G  0 lvm  /
└─sda1        8:1    0    1G  0 part /boot
[root@localhost ~]# ls /dev/sd*
/dev/sda  /dev/sda1  /dev/sda2  /dev/sdb  /dev/sdb1  /dev/sdb2  /dev/sdc  /dev/sdc1
[root@localhost ~]# pvcreate /dev/sdc1
  Physical volume "/dev/sdc1" successfully created.
[root@localhost ~]# vgdisplay
  --- Volume group ---
  VG Name               ol
  System ID             
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  4
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                3
  Open LV               3
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <59.00 GiB
  PE Size               4.00 MiB
  Total PE              15103
  Alloc PE / Size       15102 / 58.99 GiB
  Free  PE / Size       1 / 4.00 MiB
  VG UUID               DuDjhf-gZdW-7w4J-vxSW-sph2-fgfl-bkTYZe
   
[root@localhost ~]# lvdisplay | grep "LV Path"
  LV Path                /dev/ol/swap
  LV Path                /dev/ol/home
  LV Path                /dev/ol/root
[root@localhost ~]# vgextend ol /dev/sdc1
  Volume group "ol" successfully extended
[root@localhost ~]# vgdisplay ol | grep Free
  Free  PE / Size       7680 / 30.00 GiB
[root@localhost ~]# lvextend -l + 100%FREE /dev/ol/root
  Invalid argument for --extents: +
  Error during parsing of command line.
[root@localhost ~]# lvextend -l +100%FREE /dev/ol/root
  Size of logical volume ol/root changed from <37.04 GiB (9481 extents) to <67.04 GiB (17161 extents).
  Logical volume ol/root successfully resized.
[root@localhost ~]# lvdisplay
  --- Logical volume ---
  LV Path                /dev/ol/swap
  LV Name                swap
  VG Name                ol
  LV UUID                6DnU7W-fZXn-hKqs-b14I-EOEw-kJzk-NgJqFy
  LV Write Access        read/write
  LV Creation host, time localhost, 2025-11-21 20:43:17 +0530
  LV Status              available
  # open                 2
  LV Size                <3.88 GiB
  Current LE             992
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           252:1
   
  --- Logical volume ---
  LV Path                /dev/ol/home
  LV Name                home
  VG Name                ol
  LV UUID                20l9zZ-q1Vb-7HDr-OBQm-M26u-E7QC-YFXUmp
  LV Write Access        read/write
  LV Creation host, time localhost, 2025-11-21 20:43:17 +0530
  LV Status              available
  # open                 1
  LV Size                18.08 GiB
  Current LE             4629
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           252:2
   
  --- Logical volume ---
  LV Path                /dev/ol/root
  LV Name                root
  VG Name                ol
  LV UUID                z6QYjY-wiHj-d30d-RO1K-L48x-b1RE-kXWLvR
  LV Write Access        read/write
  LV Creation host, time localhost, 2025-11-21 20:43:17 +0530
  LV Status              available
  # open                 1
  LV Size                <67.04 GiB
  Current LE             17161
  Segments               2
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           252:0
   
[root@localhost ~]# sudo yum install xfsprogs.x86_64 --assumeyes
Loaded plugins: langpacks, ulninfo
Package xfsprogs-5.4.0-1.0.1.el7.x86_64 already installed and latest version
Nothing to do
[root@localhost ~]# xfs_growfs /dev/ol/root
meta-data=/dev/mapper/ol-root    isize=256    agcount=4, agsize=2427136 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=0        finobt=0, sparse=0, rmapbt=0
         =                       reflink=0
data     =                       bsize=4096   blocks=9708544, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=4740, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
data blocks changed from 9708544 to 17572864
[root@localhost ~]# df -h
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G     0  1.8G   0% /dev/shm
tmpfs                1.8G   25M  1.8G   2% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   68G   23G   45G  34% /
/dev/sda1           1014M  349M  666M  35% /boot
/dev/mapper/ol-home   19G   45M   19G   1% /home
SOFTWARE1            244G  221G   23G  91% /media/sf_SOFTWARE1
SOFTWARE2            244G  221G   23G  91% /media/sf_SOFTWARE2
tmpfs                363M   28K  363M   1% /run/user/0
/dev/sr0              59M   59M     0 100% /run/media/root/VBox_GAs_7.1.12
[root@localhost ~]# 
