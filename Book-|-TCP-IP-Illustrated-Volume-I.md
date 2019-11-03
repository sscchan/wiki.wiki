## Chapter I: Introduction
 * TCP/IP Protocol Suite are a collection of networking protocols.
 * Networking protocols are normally developed in *layers*. With each layer responsible for an aspect of the communication.
 * TCP/IP Protocol Suite consists of 4 layers:
	 * Application Layer - Telnet, FTP, Email, etc
		 * Handles the details of the particular application, eg.
			 * Telnet (Application Protocol)
			 * FTP (File Transfer Protocol)
			 * SMTP (Simple Mail Transfer Protocol)
			 * SNMP (Simple Network Management Protocol)
	 * Transport Layer - TCP (Transmission Control Protocol) and UDP (User Datagram Protocol)
		 * Provide a flow of data between hosts for the Application layer above.
	 * Network Layer - IP (Internet Protocol), ICMP (Internet Control Message Protocol), IGMP (Internet Group Management Protocol)
		 * Alternatively called *internet* layer
		 * Handles the movement of packets around the network.
	 * Link Layer - Device Drive & Interface Card
		 * Alternatively called *data-link* layer or *network interface* layer
		 * Include OS Device Driver + Network Interface Card

### TCP (Transmission Control Protocol)
* Provides a reliable flow of data between two hosts. It is concerned with:
	* Dividing data pass through it into chunks with sizes appropriate for the underlying network layer. 
	* Acknowledging received packets
	* Setting packet timeouts
	* Frees up Application layer from dealing with data transmission orchestration.

### UDP (User Datagram Protocol)
* Sends packets of data called *datagrams* from one-host to another, without any guarantee on whether the datagrams reaches the other hosts.
* Application layer utilizing UDP protocol in the transport layer will need to manage the reliability aspects of data transmission.