- Local area networks are defined in terms of the **_protocol_** and the _**topology**_ used for accessing the network. 
- The Protocol: A set of rules established for users to exchange information. 
- The topology: The network architecture of a network. 
  - The most common architectures for LANs are the ring, bus, and star.
![01fig01](https://user-images.githubusercontent.com/70959569/106291330-7dd8d980-6219-11eb-9bac-7eeb46faa41c.jpg)

- Token Ring Topology: A network topology configured in a logical ring that complements the token-passing protocol
![01fig02](https://user-images.githubusercontent.com/70959569/106291334-7dd8d980-6219-11eb-9b64-da4679417de1.jpg)
- Token Passing: A technique in which an electrical token circulates a network, and control of the token enables the user to gain access to the network
- IEEE: Institute of Electrical and Electronics Engineers, one of the major standards-setting bodies for technological development
- Deterministic: A type of network in which access to the network is provided at fixed time intervals
### Disadvantages to a Token Ring system
1. if an error changes the token pattern, it can cause the token to stop circulating
2. The ring networks rely on each system to relay data to the next user
   - A failed station can cause data traffic to cease
3. The Token Ring path must be temporarily broken if a computer or any device connected to the network is to be removed or added to the network
- **_A fix to this is to attach all the computers to a central Token Ring hub_**
-Token Ring Hub: A hub that manages the passing of the token in a Token Ring network

- **_Bus Topology_** is a system in which the computers share the media (coaxial cable) for data transmission
![01fig03](https://user-images.githubusercontent.com/70959569/106291926-3bfc6300-621a-11eb-9b7e-807b4e7b221c.jpg)
-**_Star Topology_** is the most common networking topology in today's LANs, where all networking devices connect to a central switch or _**hub**_
  - The **_Hub_** is a device that broadcasts the data it receives to all devices connected to its ports (it provides the network connection)
    - A **_Multiport Repeater_** is just another name for a hub
    - **_Broadcast_** is the transmission of data by a hub to all devices connected to the hubs ports
  - To minimize unnecessary data traffic and isolate sections of the network, a _**switch**_ can be used at the center of a star network.  
    - A **_Switch _** is a device that forwards a frame it receives directly out the port associated with its destination address
![01fig04](https://user-images.githubusercontent.com/70959569/106292971-774b6180-621b-11eb-8e9f-54db280b28a3.jpg)

- **_Mesh Topology_** is a topology in which all networking devices are directly connected
  - This provides full redundancy in the network data paths but at an increased cost
![01fig05](https://user-images.githubusercontent.com/70959569/106294225-e7a6b280-621c-11eb-8b7e-18ef430277f7.jpg)
