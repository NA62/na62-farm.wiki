# IPMI configuration
## User configuration
To change the password and user setting of the IPMI device use the script ```/workspace/na62-farm-misc/kickstart/setIPMIUsers.sh```. It will ask for some parameters that would look like following to change the setting of the 5 machines na62farm31-na62farm35:
```
PC base name: na62farm
First PC num: 31
Last PC num: 35
User: ADMIN (or the current/default user name)
Password: ADMIN (or the current/default password)
New Password: theNewPassword
```

## Boot configuration
There are two script called ```configureDiskBoot``` and ```configurePxeBoot``` changing the default boot device. They will ask for similar parameters as ```setIPMIUsers.sh``` does.

# Kickstart
To initiate the installation of the PC you can do following (WARNING: The disk will be cleared!):
```
cd /workspace/na62-farm-misc/kickstart
./register-node.sh na62farm31 farm.ks
```
There are also ks-files that can be used to install a new merger (merger.ks) and to install a new login machine (login.ks).

# Software installation
The kickstart based pxe-boot installation only installs basic packages. Afterwards you have to install the pc-farm and any self-compiled programs (boost, pf_ring, gperfool). This can be easily done by following:

```
ssh na62farmdev1 #(or any machine that is already installed)
cd /workspace/na62-farm-misc/scripts/
./installRemote.sh na62farm31 # or whatever machine you want to install
```

This procedure will take a long time (O(h)) as it compiles many libraries on the new remote machine! Afterwards you should have ```/workspace``` and ```/performance``` mounted on that machine. It should already have pf_ring loaded (check via ```ifconfig dna0```) and be ready to run na62-farm. Please refer to https://github.com/NA62/na62-farm/wiki/Programmers-Tutorial#deployment to properly install the farm binary.