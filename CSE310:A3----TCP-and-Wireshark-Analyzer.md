TCPdump/Wireshark are both tools to capture packets going on the wire. When you exchange
packets between A and B, Wireshark/TCPDump will let you capture the packets that are being
sent out and received at the node. A TCP flow starts with a TCP "SYN" and ends at a TCP "FIN". PCAP is the file format used to store the captured packets. PCAP library is a library that you can use to parse the packet capture.

Attached to the folder is the file assignment3.pcap. In this file, we have captured packets sent between 130.245.145.12 and 128.208.2.198. Node 130.245.145.12 establishes the connection (let’s call it sender) with 128.208.2.198 (let’s call is receiver) and then sends data. The trace was captured at the sender. The program is used to analyze
assignment3.pcap. 

1. Count the number of TCP flows initiated from the sender
2. For each TCP flow    
    (a) For the first 2 transactions after the TCP connection is set up (from sender to receiver), it
prints the values of the Sequence number, Ack number, and Receive Window size.    
    (b) Computes the sender throughput for data sent from sender to receiver. The throughput is
the total amount of data sent by the sender over the period of time. The period is the time
between sending the first byte to receiving the last acknowledgement.    
    (c) Computes the loss rate for each flow. Loss rate is an application layer metric.    
    Loss rate = number of packets not received / number of packets sent. 

Part B Congestion controls

For each TCP flow:    
(1) Prints the first five congestion window sizes (or till the end of the flow, if there are less than
five congestion windows). The congestion window is estimated at the sender. Congestion
window sizes are estimated per RTT.   
 
(2) Computes the number of times a retransmission occurred due to triple duplicate ack and the
number of time a retransmission occurred due to timeout.