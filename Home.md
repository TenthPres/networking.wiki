Welcome to the Tenth Networking wiki!

The goal of this wiki is to document existing infrastructure, as well as plans and dreams for the future. 

## Purpose of The Tenth IT Committee
(This probably needs a bunch of review.)
The IT Committee seeks to support the work of church staff, lay leaders, and members by planning and deploying networking infrastructure for Tenth's campus. 

## Current Projects
* [Staff WiFi](../wiki/Project:-Staff-WiFi)
* [Congregation WiFi](../wiki/Project:-Congregation-WiFi)
* [1710 & Carriage House Integration](../wiki/Project:-1710-&-Carriage-House-Integration)

## Future Projects
* Network cable installation in Carriage House (2017?)
* Server Replacement (2018?)
* Switch & Router Replacement (2026-2028)

## System Overview
There are several VLANs and logically independent but connected networks throughout the campus.  See [the list of VLANs and Subnets](../wiki/VLANs-and-Subnets) for the full overview. 

There are currently three WiFi SSIDs.  For the overview of how these are configured and used, see [the WiFi overview](../wiki/WiFi-Overview)

### Network Topology
Tenth's history of merging together old buildings has lended itself well to distributing network infrastructure throughout the campus.  There are four primary switch closets, with a fifth intended in the Carriage House. 

Recent additions and replacements of network infrastructure use the UniFi platform from Ubiquiti.  Currently, that includes switches in Delancey, Middle, and CtrlRm.  Switches have already been purchased for Ten, but have not yet arrived, and thus have not been configured or installed. 

Wireless Access Points are also all of the UniFi family. 

The Topology of UniFi devices is shown below.  A more thorough (but still incomplete) [topology is here](http://kurtz.es/tenth/networking/largerTopology.svg). 

#### UniFi Network Topology
![Current UniFi Topology](http://kurtz.es/tenth/networking/topology.png)