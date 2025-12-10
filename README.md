## -3-linux
## Домашнее задание
На виртуальной машине с Ubuntu 24.04 и LVM.
Уменьшить том под / до 8G.
Выделить том под /home.
Выделить том под /var - сделать в mirror.
/home - сделать том для снапшотов.
Прописать монтирование в fstab. Попробовать с разными опциями и разными файловыми системами (на выбор).
Работа со снапшотами:
сгенерить файлы в /home/;
снять снапшот;
удалить часть файлов;
восстановится со снапшота.
* На дисках попробовать поставить btrfs/zfs — с кэшем, снапшотами и разметить там каталог /opt.
Логировать работу можно с помощью утилиты script.

# Уменьшить том под / до 8G
Эту часть можно выполнить разными способами, в данном примере мы будем
уменьшать / до 8G без использования LiveCD.
Если вы оставили том /dev/sdb из прошлых примеров заполненным, очистите его (или создайте чистый стенд).
Подготовим временный том для / раздела:

root@ubuntu:~# pvcreate /dev/sda
  Physical volume "/dev/sda" successfully created.
  root@ubuntu:~# vgcreate otus /dev/sda
  Volume group "otus" successfully created
root@ubuntu:~# apt-get install lvm2
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
lvm2 is already the newest version (2.03.16-3ubuntu3.2).
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.

# root@ubuntu:~# vgdisplay otus
  --- Volume group ---
  VG Name               otus
  System ID             
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  1
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                0
  Open LV               0
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <64.00 GiB
  PE Size               4.00 MiB
  Total PE              16383
  Alloc PE / Size       0 / 0   
  Free  PE / Size       16383 / <64.00 GiB
  VG UUID               xcwn0o-kBje-foyW-212G-HyTy-nBel-SORYO4
   
root@ubuntu:~# vgdisplay -v otus | grep 'PV Name'
  PV Name               /dev/sda     
root@ubuntu:~# lvdisplay /dev/otus/test
  Failed to find logical volume "otus/test"
root@ubuntu:~# lvdisplay /dev/otus
root@ubuntu:~# lvcreate -l+80%FREE -n test otus
  Logical volume "test" created.
root@ubuntu:~# vgdisplay otus
  --- Volume group ---
  VG Name               otus
  System ID             
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  2
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                1
  Open LV               0
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <64.00 GiB
  PE Size               4.00 MiB
  Total PE              16383
  Alloc PE / Size       13106 / <51.20 GiB
  Free  PE / Size       3277 / 12.80 GiB
  VG UUID               xcwn0o-kBje-foyW-212G-HyTy-nBel-SORYO4
   
root@ubuntu:~# vgdisplay -v otus | grep 'PV Name'
  PV Name               /dev/sda     
root@ubuntu:~# lvdisplay /dev/otus/test
  --- Logical volume ---
  LV Path                /dev/otus/test
  LV Name                test
  VG Name                otus
  LV UUID                HXpRWB-F1xR-8SDL-HLwE-kYsx-K8qy-rvtrCe
  LV Write Access        read/write
  LV Creation host, time ubuntu, 2025-12-10 18:45:42 +0000
  LV Status              available
  # open                 0
  LV Size                <51.20 GiB
  Current LE             13106
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           252:0
   
root@ubuntu:~# vgs
  VG   #PV #LV #SN Attr   VSize   VFree 
  otus   1   1   0 wz--n- <64.00g 12.80g
root@ubuntu:~# lvcreate -L100M -n small otus
  Logical volume "small" created.
root@ubuntu:~# mkfs.ext4 /dev/otus/test
mke2fs 1.47.0 (5-Feb-2023)
Discarding device blocks: done                            
Creating filesystem with 13420544 4k blocks and 3358720 inodes
Filesystem UUID: 544bba53-ea35-45f1-9d71-14a6e166c99c
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (65536 blocks): done
Writing superblocks and filesystem accounting information: done   


