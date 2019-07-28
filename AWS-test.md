## First Login
Add public/private key pair
```
~/.ssh$ ssh ec2-user@35.180.131.159 -i ./qlvl-free.pem 
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0664 for './qlvl-free.pem' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "./qlvl-free.pem": bad permissions
Permission denied (publickey).
```
Use command `sudo chmod 400 /path/to/key.pem` to change permissions of this key file.  
Then use the default user name `ubuntu` for Ubuntu systems on AWS.
```
~/.ssh$ ssh ubuntu@35.180.131.159 -i ./qlvl-free.pem
```

First-time a user must login as `ubuntu`. After login, one can reset root password.
```
ubuntu@ip-172-31-40-3:~$ sudo passwd root
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
ubuntu@ip-172-31-40-3:~$ su
Password: 
root@ip-172-31-40-3:/home/ubuntu# 
```
But if you try to login as root, there will be an error `Please login as the user "ubuntu" rather than the user "root"`. This is because AWS only allows users to login as `ubuntu` not `root` to keep save.  
You can remove the following things in file `/root/authorized_keys`:
```
no-port-forwarding,no-agent-forwarding,no-X11-forwarding,command="echo 'Please login as the user \"ubuntu\" rather than the user \"root\".';echo;sleep 10"
```

## Login with Password
Update the `PasswordAuthentication` parameter in the `/etc/ssh/sshd_config` file (**be careful** not `/etc/ssh/ssh_config` file)：
```
PasswordAuthentication yes
```
Restart ssh service:
```
# for Ubuntu
sudo service ssh restart
# for Amazon Linux, RHEL 5 and SUSE Linux
sudo service ssh restart
```

## Basic Info
`lscpu` gives basic info of cpu cores.  
`/proc/cpuinfo` contains info of each cpu.  
`free -m` gives basic status of memory.  
`cat /proc/meminfo` gives more details.  
`dmidecode -t memory` gives hardware info of memory. (need sudo)  
`lsblk` gives basic info of hard disk and partitions.  
`fdisk -l` gives more details of hard disk and partitions.  
`df -h` give info of each partition.  

## Format and mount an EBS volume on Linux
Reference: [To format and mount an EBS volume on Linux](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html)

### Step 1
Use the `lsblk` command to view your available disk devices and their mount points (if applicable) to help you determine the correct device name to use. The output of `lsblk` removes the `/dev/` prefix from full device paths.
```
tao@ip-172-31-39-31:~$ lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
loop0         7:0    0   18M  1 loop /snap/amazon-ssm-agent/1335
loop1         7:1    0 88.4M  1 loop /snap/core/7169
loop2         7:2    0 88.5M  1 loop /snap/core/7270
loop3         7:3    0   18M  1 loop /snap/amazon-ssm-agent/1455
nvme1n1     259:0    0  500G  0 disk 
nvme2n1     259:1    0   32G  0 disk 
nvme0n1     259:2    0  500G  0 disk 
nvme3n1     259:3    0    8G  0 disk 
└─nvme3n1p1 259:4    0    8G  0 part /
```
### Step 2
Determine whether there is a file system on the volume. Use the `file -s` command to get information about a device. If the output shows simply *data*, as in the following example output, there is no file system on the device and you must create one.
```
tao@ip-172-31-39-31:~$ sudo file -s /dev/nvme2n1 
/dev/nvme2n1: data
```
If the device has a file system, the command shows information about the file system type. For example, the following output shows a root device on an Ubuntu system.
```
tao@ip-172-31-39-31:~$ sudo file -s /dev/nvme3n1
/dev/nvme3n1: DOS/MBR boot sector
```
### Step 3
(Conditional) **If you discovered that there is a file system on the device in the previous step, skip this step.** If you have an empty volume, use the mkfs -t command to create a file system on the volume.
```
tao@ip-172-31-39-31:~$ sudo mkfs -t ext4 /dev/nvme2n1
mke2fs 1.44.1 (24-Mar-2018)
Creating filesystem with 8388608 4k blocks and 2097152 inodes
Filesystem UUID: 541408cd-db0f-4fc3-bd9e-9caacc33d871
Superblock backups stored on blocks: 
        32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
        4096000, 7962624

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (65536 blocks): done
Writing superblocks and filesystem accounting information: done   

```
### Step 4
Use the `mkdir` command to create a mount point directory for the volume. The mount point is where the volume is located in the file system tree and where you read and write files to after you mount the volume. The following example creates a directory named /data.
```
tao@ip-172-31-39-31:~$ sudo mkdir /ssddir
[sudo] password for tao: 
```
Use the following command to mount the volume at the directory you created in the previous step.
```
tao@ip-172-31-39-31:~$ sudo mount /dev/nvme2n1 /ssddir
```
Review the file permissions of your new volume mount to make sure that your users and applications can write to the volume. 
### Step 5
The mount point is not automatically preserved after rebooting your instance. For Ubuntu 18.04 use the lsblk command. See [reference](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html#ebs-mount-after-reboot).
```
tao@ip-172-31-39-31:~$ sudo lsblk -o +UUID
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT                  UUID
loop0         7:0    0   18M  1 loop /snap/amazon-ssm-agent/1335 
loop1         7:1    0 88.4M  1 loop /snap/core/7169             
loop2         7:2    0 88.5M  1 loop /snap/core/7270             
loop3         7:3    0   18M  1 loop /snap/amazon-ssm-agent/1455 
nvme1n1     259:0    0  500G  0 disk                             
nvme2n1     259:1    0   32G  0 disk /ssddir                     541408cd-db0f-4fc3-bd9e-9caacc33d871
nvme0n1     259:2    0  500G  0 disk                             
nvme3n1     259:3    0    8G  0 disk                             
└─nvme3n1p1 259:4    0    8G  0 part /                           35d31406-c66e-4cc2-8630-2cfbecbddebc
```
Open the `/etc/fstab` file using any text editor, such as **nano** or **vim**.  
Add the following entry to `/etc/fstab` to mount the device at the specified mount point. The fields are the UUID value returned by blkid (or lsblk for Ubuntu 18.04), the mount point, the file system, and the recommended file system mount options.
```
UUID=541408cd-db0f-4fc3-bd9e-9caacc33d871  /ssddir  ext4  defaults,nofail  0  2
```
Then you should go to aws console to **reboot** the instance and use `lsblk` command to check whether the volume is mounted.
```
tao@ip-172-31-39-31:~$ sudo lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
loop0         7:0    0 88.4M  1 loop /snap/core/7169
loop1         7:1    0   18M  1 loop /snap/amazon-ssm-agent/1455
loop2         7:2    0 88.5M  1 loop /snap/core/7270
loop3         7:3    0   18M  1 loop /snap/amazon-ssm-agent/1335
nvme0n1     259:0    0    8G  0 disk 
└─nvme0n1p1 259:1    0    8G  0 part /
nvme1n1     259:2    0   32G  0 disk /ssddir
nvme2n1     259:3    0  500G  0 disk 
nvme3n1     259:4    0  500G  0 disk 
```
**NOTE**: the name of the volumes are changed after rebooting.