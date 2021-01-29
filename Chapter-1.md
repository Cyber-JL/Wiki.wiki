# Notes
- local area network (LAN), is a network of users that share computer resources in a limited area.

## NETWORK TOPOLOGIES
- Local area networks are defined in terms of the **_protocol_** and the _**topology**_ used for accessing the network. 
- The Protocol: A set of rules established for users to exchange information. 
- The topology: The network architecture of a network. 
  - The most common architectures for LANs are the ring, bus, and star.
![01fig01](https://user-images.githubusercontent.com/70959569/106291330-7dd8d980-6219-11eb-9bac-7eeb46faa41c.jpg)

- Token Ring Topology: A network topology configured in a logical ring that complements the token passing protocol
![01fig02](https://user-images.githubusercontent.com/70959569/106291334-7dd8d980-6219-11eb-9b64-da4679417de1.jpg)
- Token Passing: A technique in which an electrical token circulates around a network, and control of the token enables the user to gain access to the network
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

- **_Mesh Topology_** is a topology in which all networking devices are directly connected to each other
  - This provides full redundancy in the network data paths but at an increased cost
![01fig05](https://user-images.githubusercontent.com/70959569/106294225-e7a6b280-621c-11eb-8b7e-18ef430277f7.jpg)

# The OSI Model
- the Open Systems Interconnection or OSI reference model, developed by the International Organisation for Standardization, was created to enable different types of networks to be linked together

![01fig06](https://user-images.githubusercontent.com/70959569/106294786-99de7a00-621d-11eb-9fbd-41716217f5ab.jpg) 
| Layer  |  Function |  Examples   |   
|---|---|---|
|7. Application|Interacts with application programs that incorporate a communication component such as your Internet browser and email. This layer is responsible for logging the message in, interpreting the request, and determining what information is needed to support the request.|HTTP, FTP, SMTP (email)|  
|6. Presentation   | Accepts and structures the messages for the application. It translates the message from one code to another, if necessary. This layer is responsible for data compression and encryption.   |ASCII, JPEG|  
|5. Session|Provides the control functions necessary to establish, manage, and terminate the connections as required to satisfy the user request. |NFS, SQL|  
|4. Transport| Is concerned with message integrity between source and destination. It also segments/reassembles (the packets) and handles flow control. |TCP, UDP|  
|3. Network|Accepts outgoing messages and combines messages or segments into packets, adding a header that includes routing information. It acts as the network controller.|IP, IPX|  
|2. Data link|Handles error recovery, flow control (synchronization), and sequencing (which terminals are sending and which are receiving). It is considered the “media access control layer” and is where media access control (MAC) addressing is defined|MAC addresses|  
|1. Physical|Provides the electrical and mechanical connection to the network|NICs, twisted-pair cable, fiber|  

_**Note**_

_Network administrators often describe networking problems by layer number. For example, a physical link problem is described as a layer 1 problem; a router problem is a layer 3 issue; and so on_



|   |   |   
|---|---|
|   |   |   
|   |   |   
|   |   |                
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |





***


## Reading Questions
What is the most common network topology? 
-Star

A protocol defines the network architecture used to interconnect the networking equipment
- False

In an Ethernet LAN who assigns the MAC Address to an Ethernet interface?  
- Hardware manufacture

The MAC address on a Windows computer can be accessed by typing ipconfig /all from the command prompt. 
- True

True/False: A network protocol is a set of rules established for users to exchange information.
- True

Which of the following is a valid IPv4 address?
- An IP address is a set of numbers that identify your computer on a network. IPV4, the traditional numbering scheme, uses four integers ranging from zero to 255 and set apart by periods. For example, "204.120. 0.15" is a valid IPV4 address.

The intent of the OSI Model is to provide a framework for networking that ensures compatibility in the network hardware and software.

Mnemonic to help remember the 7 layers of the OSI Model and record it here:
People
don't
need
those
stupid
packets
anyway

In computer networking, MAC stands for media access control.

A MAC address is 6 bytes, or 12hex characters, in length.

The first 6 digits of a MAC address are called the organizationally unique identifier (OUI) and are used to indicate the vendor of the network interface.


  