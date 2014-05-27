# 2015 run

For the 2015 run the Straw tracker will not participate in L0. Therefore all data coming from the Straws has to be stored and matched with the L2 triggers offline.

In total 32 boards will send data from the Straw stations. Every station will pipe all it's data to one single PC via UDP (for the port see the parameter 'strawReceivePort'). This PC will concatenate all frames received during one burst and write it to a file stored at the merger at ```/straws/```. The format of those files will be ```$runNumber-$burstID-$PCID.dat```.