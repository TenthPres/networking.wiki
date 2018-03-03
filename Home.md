Welcome to the Tenth Networking wiki!

The goal of this wiki is to document existing infrastructure, as well as plans and dreams for the future. 


## Current Projects
* Installation of additional Access Point in 1710 Residence (March 2018)
* [1710 & Carriage House Integration](../wiki/Project:-1710-&-Carriage-House-Integration) (March 2018?)

## Future Projects
* Network cable installation in Carriage House (2018?)
* Server Replacement (2018?)

## Past Projects
* [Staff WiFi](../wiki/Project:-Staff-WiFi) (2017)
* [Congregation WiFi](../wiki/Project:-Congregation-WiFi) (2016)

## System Overview
Our networking infrastructure is unified under one system, and is segmented into different networks via [VLANs](https://en.wikipedia.org/wiki/Virtual_LAN).  This allows us to run logically independent networks on common infrastructure.  See [the list of VLANs and Subnets](../wiki/VLANs-and-Subnets) for the full breakdown of these networks. 

Tenth-owned network hardware is mostly of the [UniFi family](https://unifi-sdn.ubnt.com/), and is managed via the [UniFi Control system](https://unifi.ubnt.com). 

WiFi coverage has been steadily improving around campus.  WiFi is also managed through the UniFi system.  There are currently three WiFi SSIDs.  For the overview of how these are configured and used, see [the WiFi overview](../wiki/WiFi-Overview)

### Network Topology
Tenth's history of merging buildings has led to an interesting collection of mixed infrastructure.  There are five IDFs, roughly one per building. 

The Topology of UniFi devices is shown below.  A more thorough (but still incomplete) [topology is here](http://kurtz.es/tenth/networking/largerTopology.svg). 

#### UniFi Network Topology
![Current UniFi Topology](http://kurtz.es/tenth/networking/topology.png)