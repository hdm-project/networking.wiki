# Please note: This is to be constructed

# Process, Architecture under the Hood
Basically this is a wrapper for simplepeer creating a star of connections around the "MAIN" (center) with a group ID (GID).  

## Starting up
![Start](https://github.com/hdm-project/networking/wiki/startup.PNG)  
The MAIN defines the GroupID (GID) before listening on its very own peer, which can be reached via GID + 'MAIN'. Any participant or client of the network can be sure that this peer exists for the group.

## The 'ALL' peer  
Very simple principle. The network also features a peer for everyone via: GID + 'ALL'

## Getting a Client ID (CID)
![CID](https://github.com/hdm-project/networking/wiki/generatingID.PNG)  

After the Client is connected to the MAIN he:  

1. receives a list of existing CIDs in the network  
1. generates a CID for himself  
1. checks for existence of the CID, if necessary goes one step back
1. starts listening on the peer: GID + CID and sends his CID to the MAIN
1. the MAIN then publishes the new CID list via the GID + 'ALL' peer.

![test](https://github.com/hdm-project/networking/wiki/Client.PNG)