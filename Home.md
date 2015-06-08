##Manual Install Steps
Connect to the VM
```
vagrant ssh
sudo su -
```
Make directories:
As root:
```
mkdir -p /u01/12.1.0/grid
mkdir -p /u01/app/12.1.0/grid
mkdir -p /u01/app/grid
mkdir -p /u01/app/oracle
```
Update premissions:
```
chown -R grid:oinstall /u01
chmod -R 775 /u01/
chown oracle:oinstall /u01/app/oracle
```
Add umask setting:
```
su - grid
vi .bash_profile
   umask 022
source .bash_profile
```
Set resource limits
```
ulimit -Su 2047
ulimit -Ss 10240
```
As root add the following to limits.conf:
```
vi /etc/security/limits.conf
grid     soft     nofile      1024
grid     hard     nofile      65536 
grid     soft     nproc       2047
grid     hard     nproc       16384
grid     soft     stack       10240
grid     hard     stack       32768
```
Configure the Oracle ASM library driver
```
/usr/sbin/oracleasm configure -i

Configuring the Oracle ASM library driver.

This will configure the on-boot properties of the Oracle ASM library
driver.  The following questions will determine whether the driver is
loaded on boot and what permissions it will have.  The current values
will be shown in brackets ('[]').  Hitting <ENTER> without typing an
answer will keep that current value.  Ctrl-C will abort.

Default user to own the driver interface [grid]: grid
Default group to own the driver interface [asmadmin]:asmadmin
Start Oracle ASM library driver on boot (y/n) [y]: 
Scan for Oracle ASM disks on boot (y/n) [y]: 
Writing Oracle ASM library driver configuration: done

/usr/sbin/oracleasm init
```
Create partition table and mark for use with ASM
```
fdisk /dev/sdb
n
p
1
<enter>
<enter>
w

/usr/sbin/oracleasm createdisk asmdisk1 /dev/sdb1

/usr/sbin/oracleasm listdisks
ASMDISK1
```
Pre-requirements for GUI client install
```
yum install -y tigervnc-server
yum install -y xterm
yum install -y twm

su - grid

[grid@localhost ~]$ vncserver

oracle

New 'localhost.localdomain:2 (grid)' desktop is localhost.localdomain:2

Starting applications specified in /home/grid/.vnc/xstartup
Log file is /home/grid/.vnc/localhost.localdomain:2.log

Start vnc viewer (client):
```