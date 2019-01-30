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