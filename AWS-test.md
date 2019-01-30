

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