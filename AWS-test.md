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
