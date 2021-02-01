- _**ping**_: Command used to test that a device on the network is reachable
- _Usage ping[-t][-a][-n count)[-1 size][-f -i TTL][-v TOS] [-r count][-s_

  _count]_

_[[-j host-list]:[-k host-list][-w timeout] destination-list_

_Options_

_-t Ping the specified host until stopped_

 _To see statistics and continue, type Control-Break_

 _To stop, type Control-C_

_-a Resolve addresses to host-names_

_-n count Number of echo requests to send_

_-1 size Send buffer size_

_-f Set Don’t Fragment flag in packet_

_-I_

_TTL Time To Live v_

_TOS Type Of Service_

_r count Record route for count hops_

_s count Timestamp for count hops_

_j host-list Loose source route along host-list_

_k host-list Strict source route along host-list_

_w timeout in milliseconds to wait for each reply_

- The following is an example of pinging another computer on the network to verify that the computers are communicating. In this example, computer 1 is used to ping computer 2. Remember that the ping command is executed from the command window:

_ping 10.10.10.2_

_Pinging 10.10.10.2 with 32 bytes of data:_

_Reply from 10.10.10.2: bytes 32 time<1ms TTL 128_

_Reply from 10.10.10.2: bytes 32 time<1ms TTL 128_

_Reply from 10.10.10.2: bytes 32 time<1ms TTL 128_

_Reply from 10.10.10.2: bytes 32 time<1ms TTL 128_

_Ping statistics for 10.10.10.2:_

- The text shows that 32 bytes of data is being sent to the computer with the IP address 10.10.10.2. “Reply from 10.10.10.2” indicates that computer 2 received the message. If the computer at IP address 10.10.10.2 did not respond, the message “Request timed out.” is displayed:

_ping 10.10.10.2

Pinging 10.10.10.2 with 32 bytes of data:

Request timed out.

Request timed out.

Request timed out.

Request timed out.

Ping statistics for 10.10.10.2:

 Packets: Sent = 4, Received = 0, Lost= 4

(100% loss),_
 _Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),_

_Approximate round trip times in milli-seconds:_

 _Minimum = 0ms, Maximum = 0ms, Average = 0ms_
