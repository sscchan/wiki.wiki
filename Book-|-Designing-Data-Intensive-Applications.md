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
    * Synchronous network reserves specific bandwidth, but if the bandwidth is unused, no opportunistic usage can occur, leading to overall lower utilization.
    
### Unreliable Clocks
  * Because communication is not instantaneous, it makes it difficult to determine the order in which things happened when multiple machines are involve.
  * Commonly used protocol to synchronize time is Network Time Protocol (NTP)
  * Time-of-date clocks is unsuitable for measuring elapsed time / duration (since it ignore leap seconds)
  * Monotonic clock is suitable for measuring a duration 
    * But the absolutely value is not useful to tell time.
  * Multiple CPUs may have different clocks and present time that are not the same
  * *slewing* the clock means to adjust the frequency at which the monotonic clock moves forward
  * *smearing* is when NTP server spreads a leap second over the day
  * NTP synchronization can only be as good as the network delay
  * Hardware clocks are virtualized - VM scheduler may pauses a VM, which may manifest with the clock jumping forward to an application inside the paused VM.
  * If you use software that requires synchronized clocks, it is essential that you also carefully monitor the clock offsets between all machines

  #### Process Pauses
   * Process may pause between checking time (to see if an operation is go-ahead or not) to actually executing the operation (which may be delayed due to say, garbage collection, VM suspension, thread, swap to disk, SIGSTOP).
  
### Knowledge Truth and Lies
  * A node in the network cannot know anything for sure - it can only make guesses based on the message it receives, and can only find out status of other node by exchanging messages with it.
  * We can approach it by making assumptions the *system model* and design actual systems to meet these assumptions.

  #### Truth is Defined by the Majority
  * A node cannot trust its own judgement of a situation (it can be in GC, or outgoing packets are all drop), a distribution system must rely on a *quorum* amongst the nodes. 
  * If a quorum has decided a node is dead, the node should step down, regardless of whether it think itself is dead or not. 
  
  #### System Requiring One Thing
  * Only *one* node is to be leader for a database partition
  * Only one transaction is client is allowed to hold the lock for a resource. 
  * Only one user is allowed to register a particular username.

  #### Fencing Tokens Solution
   * Using a lock or lease to protect a resource, we need to make sure a node under a false belief of holding the lock cannot disrupt thee system. 
   * A autoincrementing fencing token value is returned whenever a lock is acquired by a node. On write to a protected resource, the token value is passed to the resource. If the token has a lower value than the latest token value, the write is rejected.
   * Fencing token DOES NOT protect against scenarios where a client wants to subvert the system's guarantees (a dishonest client / node).
   * 

  #### Byzantine Faults
   * Byzantine Faults are faults where some of the nodes are malfunctioning and are not obeying the protocol, or if malicious attacks are interfering with the network. Examples include
    * Corrupted CPU register / memory due to radiation
    * Decentralized network of participants with conflicting interests (solved by say, Bitcoin / Blockchain). 
   * We can typically assume no Byzantine Faults for our design. As we can trust our datacenter and radiation levels are low. It is also incredibly expensive to engineer system to be Byzantine fault-tolerant that'll require hardware level support.
   * Byzantine Faults are more relevant in P2P network applications.
 
 #### Weak forms of lying
  * Corrupted network packets sometime escape TCP / UDP checksum mechanisms. Can be remedied with checksum at application protocol level.
  * Basic santiy checking of values (protocol parsing). E.g. checking string sizes to prevent  out-of-memory DOS by large string inputs

### System Model and Reality
 * System model is an abstraction that describes what things an algorithm may assume.

 * Synchronous Model
    * Bounded Network Delay
    * Bounded Network Pauses
    * Bounded Clock Error
    * Not assume exactly synchronized clocks
    * Not realistic of real system
  
  * Partially Synchronous Model
    * System behaves like a Synchronous Model most of the time, but sometime exceed Network Delay, Pauses and Clock Drift which may become arbitrarily large.
    * Eventually returns to a Synchronous State
    * Realistic model for many systems
  
  * Asynchronous model
    * No timing assumption - no clock exists (no timeouts). 

 * We must also consider common node failure scenarios:
   * Crash-stop faults
     * Assumes node can fail by crashing and is gone forever
   * Crash-recovery faults
      * Assume node may crash any moment, but can respond again after some unknown time. Node assumed to have nonvolatile storage that is preserved, but in-memory state is assumed to be lost.
   * Byzantine (arbitrary) faults
      * Node can do anything - including trying to trick and deceive other nodes. 

  * In modeling real systems, Partially Synchronous Model with Crash-Recovery faults are most useful.

  ### Correctness of an algorithm
   * To define what is "correct" we can define the algorithm's property in relation to its input and output. 

  #### Safety vs Liveness Properties
   * Safety is defined as "nothing bad happens" - we can point to the operation where something bad happens, and it cannot be undone
   * Liveness is defined as "something good eventually happens" - property where it doesn't hold at some point in time, but it may eventually will.
   * We typically make sure safety properties hold at all times, whilst making compromises / caveats for liveness properties.

    
