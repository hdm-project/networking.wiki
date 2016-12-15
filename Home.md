# Please note: This is to be constructed

## Step 1:
Building the wrapper by building the presenter architecture of our porject

# Process, Architecture under the Hood
Basically this is a wrapper for [simplepeer](https://github.com/feross/simple-peer) creating a star of connections around the "MAIN" (center) with a group ID (GID).  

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

## The Client/Participant State  
![Client](https://github.com/hdm-project/networking/wiki/Client.PNG)  
This represents the usual state of the client  

* he has his own peer via GID + CID he can be contacted with
* he has the GID + 'ALL' peer (for example to receive CIDs from new participants)
* he has a list of all CIDs to directly contact other participants

## Sending a message to another participant (P)
![Sending](https://github.com/hdm-project/networking/wiki/sending.PNG)  

1. To send a message to another participant we need to open a peer connection. We construct the identifier for the client to be adressed using the GID and the addressees CID.
1. When the connection is established we can send data via our peer with our own CID as "sender" and P's CID as "target"
1. P will receive the message (since it is "his peer")
1. P can answer by putting C's CID into the paket as "target" and his own CID as "sender"
1. C will see (haha), that he is the "target" for the packet and accepts it

### Why do we put all those CIDs in there?
Simplepeer is designed to create a meshed network. Thus we must consider another peer X, upon sending a message from C to P and vice versa. To not get confused with messages we use the CIDs we have anyhow, so X can simply discard any unrelevant packages (target: not X).  
Technically when sending from C we would not need "target: CID of P", but it is nice to have to keep our packets of the same structure.

## API
Yet to be determined, probably gonna run with an event driven thingy