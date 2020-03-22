## Chapter 8: The Trouble with Distributed Systems
* In a distributed systems, there are *partial failures* where some parts of the system is broken in some unpredictable way. Whereas a single computer typically undergo *complete failure* by design.
* Partial failures are *non-deterministic*

### Large Scale Computing Systems and Fault Handling Philosophies
 * HPC / Supercomputers 
   * Saves checkpoint to durable storage regularly, and stop computation if any component fails, and resume from durable storage
 * Cloud Computing (multi-tenant datacenters commodity computers, elastic scaling) 
   * Complete failure of application is not acceptable, 
 * Traditional enterprise datacenter - somewhere in between the spectrum of HPC and Cloud Computing.

---

  * Internet and datacenter internal networks are *asynchronous packet networks* where a node can send a message and there is no guarantees the time to arrival or whether it will arrive at all. Some examples of failure / delays are:
    * packet is loss (network cable unplugged)
    * request is in a queue (because network is overloaded)
    * remote node has failed (crashed / powered down)
    * remote node temporarily stop responding (e.g. long garbage collection)
    * response from the remote node lost in network
    * response from the remote node enqueued or delay due to busy network

 * A sender can't even tell if the packet is delivered - and its impossible to tell why something hasn't been delivered.
 * Timeout assumes after some predetermined time if a response is not forthcoming, it's not going to arrive. But sender still don't know if the packet made it to the recipient. 
 * Public cloud service are notorious for having frequent transient network glitches. 
 * Handling network faults is not necessarily mean tolerating them - a valid approach will simply show error messages to your users, but you'll need to understand how your network react to problems and can recover from them. 
 * Even if TCP acknowledge a packet has been delivered, the remote node's application may have crashed before processing it. 

#### Fault Detection
 * In specific circumstances, you may be able to get some sort of feedback (that you cannot count on). 
   * Destination OS may refuse TCP connections (RST or FIN packet replies).
   * Destination node process crashes, but its OS is still up; OS can notify other nodes to take remedial action.
   * Direct query of hardware link failure from switch management interfaces
   * Router detect IP address is unreachable and sends a ICMP Destination Unreachable packet.
 * Positive feedback must be sent by the remote node's application itself to be sure of a successful request.

#### Timeout & Unbound Delays
 * No simple answer to how long to wait before timing out.
   * Premature declaring a node is dead is problematic, if node is actually alive and in middle of performing some action, another node takes over and action is being performed twice.
   * Load is transfer to other nodes when one is declared dead. This is problematic because it may merely be slowed due to the high load that (every node) is experiencing. Transferring load in these circumstances may cascade into multiple failures. 
   * Asynchronous network have unbound delays where there is no upper limit to packet delivery delays

    ##### Network Congestion & Queuing
    * If several node simultaneously try to send packets to the same destination, the switch must queue them up and feed them into the link destination one by one. If the queue fills up, packets will be dropped. (Switch-queue delay)
    * If the destination node's CPU is at 100% utilization, the OS will enqueue it for an arbitrary amount of time. (CPU Scheduling Delay)
    * In VM environment, OS is paused for tens of ms whilst another VM uses the CPU, the paused VM's network input is enqueue by the VM system monitor. (VM Scheduling Delay)
    * TCP perform flow control (self-throttle) to prevent congesting downstream network links, enqueuing data at the sender node.
    * Queueing delays have an especially wide range when a system is close to its maximum capacity.
    * Shared resources in multi-tenants cloud environments have unpredictable resource usage contention, and batch operations such as MapReduce can saturate network links.

    ### Synchronous vs Asynchronous Networks
    * An example of synchronous network is traditional fixed-line telephone network where a dedicated circuit is established providing a known, fixed bandwidth. Since there is no queueing, the end-to-end latency is fixed, so called *bounded delay*
    * Datacenter networks and internet uses package switching as it is optimized for bursty traffic. (Audio and Video uses consistent traffic in bitrates).
    * Synchronous network reserves specific bandwidth, but the downside is utilization is low as unused, reserved, bandwidth is not used. 






