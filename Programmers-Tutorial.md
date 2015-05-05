# X2go (remote desktop)
The main develop machine is na62farmdev1. You can use x2goclient to log to this machine: ```yum install x2goclient```. Please use xfce as "Session type" setting and your normal CERN account password. Alternatively you can use the client which is already installed on that machine:
```
ssh -XYC yourNiceName@na62farmdev1 "x2goclient"
```
From there you can log to localhost or na62farmdev1.

# Eclipse
Every machine mounts /performance which stores an Eclipse installation: To start it type ```/performance/eclipse/eclipse```. If you want to run the program within eclipse (e.g. for debugging with gdb) you need to be root, so please start eclipse as root.

As workspace select ```/workspace``` which is also mounted on every farm pc.

# Development
Please visit [[Development]] to see a guide about how to develop and deploy the pc-farm software.