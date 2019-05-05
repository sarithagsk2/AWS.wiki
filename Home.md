Welcome to the AWS wiki!



To look at all the running processes on Linux/Mac: ps -aef
To look for case insensitive pattern: grep -i <pattern> <filename>
To list all the block devices: lsblk
To list all the file systems and used space: df -kh


Create passwordless login:
1) Create public key on your local machine, if its not already there: ssh-keygen -t rsa
2) Create .ssh on remote machine: mkdir ~/.ssh
3) copy local machine's public key from id_rsa.pub  file onto onto remote machine's ~/.ssh/authorized_keys.
4) On remote machine set permissions to ~/.ssh keys file: chmod 700 .ssh; chmod 640 .ssh/authorized_keys









Endpoint URL:

Access Key:

Secret Key:

IAM (Identity and Access Management) User:

Bucket:

Object:


