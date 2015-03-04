## Overview
A PacketHandler thread is responsible for receiving incoming frames from the detector via one single NIC receive queue. Hence there is one thread spawned for every queue. To change the number of receive queues you have to change the RSS parameter of the pf_ring DNA igbe driver. Please have a look at the script /performance/load-pf_ring.

Additionally the PacketHandler is responsible for sending frames like MRPs and gratuitous ARP requests.