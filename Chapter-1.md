# Chapter 1 Summary
-This chapter introduces the basic concepts of computer networking. It presents the technologies and techniques for assembling a computer network using the Ethernet protocol. You should now understand the following major topics:
  - The various LAN topologies
  - The concept of CSMA/CD in the Ethernet protocol
  - The structure of the Ethernet frame
  - The purpose of a network interface card
  - The purpose of a MAC address
  - How to determine the MAC address for a computer
  - The purpose and structure of an IP address
  - The concept of private IP addresses
  - The OSI model
  - The network topologies and technologies used to implement twisted-pair computer networks
  - How to configure and verify a computer’s IP address
  - How to configure a home network and an office LAN
  - The purpose of the link light
  - The purpose of using ping to test a network connection

## Notes
- local area network (LAN) is a network of users that share computer resources in a limited area.

## NETWORK TOPOLOGIES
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

# The OSI Model
- the Open Systems Interconnection or OSI reference model, developed by the International Organisation for Standardization, was created to enable different types of networks to be linked together

![01fig06](https://user-images.githubusercontent.com/70959569/106294786-99de7a00-621d-11eb-9fbd-41716217f5ab.jpg) 
| Layer  |  Function |  Examples   |   
|---|---|---|
|7. Application|Interacts with application programs that incorporate a communication component such as your Internet browser and email. This layer is responsible for logging the message in, interpreting the request, and determining what information is needed to support it.|HTTP, FTP, SMTP (email)|  
|6. Presentation   | Accepts and structures the messages for the application. It translates the message from one code to another, if necessary. This layer is responsible for data compression and encryption.   |ASCII, JPEG|  
|5. Session|Provides the control functions necessary to establish, manage, and terminate the connections required to satisfy the user request. |NFS, SQL|  
|4. Transport| Is concerned with message integrity between source and destination. It also segments/reassembles (the packets) and handles flow control. |TCP, UDP|  
|3. Network|Accepts outgoing messages and combines messages or segments into packets, adding a header that includes routing information. It acts as the network controller.|IP, IPX|  
|2. Data link|Handles error recovery, flow control (synchronization), and sequencing (which terminals are sending and which are receiving). It is considered the “media access control layer” and is where media access control (MAC) addressing is defined|MAC addresses|  
|1. Physical|Provides the electrical and mechanical connection to the network|NICs, twisted-pair cable, fiber|  

_**Note**_

_Network administrators often describe networking problems by layer number. For example, a physical link problem is described as a layer 1 problem; a router problem is a layer 3 issue; and so on_

##The Ethernet LAN

- The networking protocol that is used in most modern computer networks is Ethernet, which is a carrier sense multiple access with collision detection (_**CSMA/CD**_) protocol for local area networks.
- The information in an Ethernet network is exchanged in a _**frame**_ format.
   - The **_frame_** provides a grouping of the information for transmission; this includes the header, data, and trailer.

-  The header              
   - The header consists of the preamble, start frame delimiter, destination and source addresses, and length/type field.
         
-  The data
   - The actual data being transmitted, followed by the padding used to bring the total number of bytes up to the minimum of 46 if the data field is less than 46 bytes.    
        
-  The trailer
   - The last part of the frame is a 4-byte cyclic redundancy check (CRC) value used for error checking. 
![01fig07](https://user-images.githubusercontent.com/70959569/106390579-093ba180-63b7-11eb-9c36-02a4c28dfde2.jpg)

| Preamble  |An alternating pattern of 1s and 0s used for synchronization.   |   
|Start frame delimiter   |A binary 8-bit sequence of 1 0 1 0 1 0 1 1 that indicates the start of the frame.   |   
|Destination MAC address and source   |The unique media access control address associated with each computer’s Ethernet network interface card (NIC) or network adapter.   |                
|MAC address   |The associated MAC address, which is 6 bytes (12 hex characters) in length.   |
|Length/type   |An indication of the number of bytes in the data field if this value is less than 1500. (If this number is greater than 1500, it indicates the type of data format—for example, IP and IPX.)   |
|Data   |The variable length of data being transferred from the source to the destination.   |
|Pad   |A field used to bring the total number of bytes up to the minimum of 64 if the data field is less than 64 bytes.   |
|Frame check sequence   |A 4-byte CRC value used for error detection. The CRC is performed on the bits from the destination MAC address through the Pad fields. If an error is detected, the frame is discarded.   |

**_Note_**
- _The minimum length of the Ethernet frame is 64 bytes from the destination MAC address through the frame check sequence. The maximum Ethernet frame length set by the IEEE 802.3 standard is 1518 bytes: 6 bytes for the destination MAC address, 6 bytes for the source MAC address, 2 bytes for length/type, and 1500 bytes for the data. Ethernet jumbo frames now allow for 9000-byte payload frames with a payload size of 8960 bytes of data._

- _**MAC Adress**_ (media access control)
    - The MAC address is 6 bytes, or 48 bits, in length. The address is displayed in 12 hexadecimal digits. The first 6 digits are used to indicate the vendor of the network interface, also called the _**organizationally unique identifier (OUI)**_, and the last 6 numbers form a unique value for each NIC assigned by the vendor. IEEE is the worldwide source of registered OUIs.
    - **_Organizationally Unique Identifier (OUI)_** is the first 3 bytes of the MAC address that identifies the manufacturer of the network hardware
    -The MAC address, also called the Ethernet, physical, hardware, or adapter address can be obtained from computers operating under Microsoft Windows by typing the ipconfig /all command while in the command mode or at the MS-DOS prompt.

**_SUMMARY_**
-The MAC address provides the information that ultimately enables the data to reach a destination in a LAN. This is also how computer 1 and the printer communicated directly in the star topology. The switch stored the MAC addresses of all devices connected to its ports and used this information to forward the data from computer 1 directly to the printer. The switch also used the MAC address information to forward the data from computer 5 to computer 6 
|Company ID-Vendor Serial Number   |Manufacturer (Company ID)   |   
|---|---|
| 00-AA-00-B6-7A-57  |Intel Corporation (00-AA-00)   |   
| 00-00-86-15-9E-7A  | Megahertz Corporation (00-00-86)  |   
|00-50-73-6C-32-11   |Cisco Systems, Inc. (00-50-73)   |                
|00-04-76-B6-9D-06   |3COM (00-04-76)   |
|00-0A-27-B7-3E-F8   |Apple Computer, Inc. (00-0A-27)   |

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

In an Ethernet LAN, who assigns the MAC Address to an Ethernet interface?  
- Hardware manufacture

The MAC address on a Windows computer can be accessed by typing ipconfig /all from the command prompt. 
- True

True/False: A network protocol is a set of rules established for users to exchange information.
- True

Which of the following is a valid IPv4 address?
- An IP address is a set of numbers that identify your computer on a network. IPV4, the traditional numbering scheme, uses four integers ranging from zero to 255 and is set apart by periods. For example, "204.120. 0.15" is a valid IPV4 address.

The OSI Model intends to provide a framework for networking that ensures compatibility in the network hardware and software.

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

The first 6 digits of a MAC address are called the organizationally unique identifier (OUI) and are used to indicate the network interface vendor.


  