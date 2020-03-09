## Chapter 4: The Transport Layer
* Transport layer deliver data to and receive transport layer protocols of other hosts.
* In TCP/IP, `UDP` and `TCP` are the only 2 transport layer protocols.
* TCP provides connection based, reliable connections
 * connection based means that connection is established as communication begins, and the parameters of the communication is negotiated and agreed on.
 * reliable means that acknowledgement is sent on data received. 
 * TCP (the protocol) ensures that a message is divided into the packets that IP (protocol) manages and is also responsible to reassembling them.
 * Uses 3 way handshake to establish connection.
   1. Host A Request to acknowledge at port X\
   1. Host B Acknowledge
   1. Host A Send confirmation of connection
* UDP provides connectionless, unreliable communication.
  * UDP is like teaching a class over TV broadcast - the sender doesn't get acknowledgement or care whether receivers gets it.
  * UDP can be used by a host to request for a service without knowing where the service is located.

## Chapter 5: The Application Layer
* Application layer is the layer whee requests for layer and services are processed. Each application listens to their respective ports for data.