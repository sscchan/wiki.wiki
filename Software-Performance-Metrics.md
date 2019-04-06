### Latency ###
#### Measure Latency ####
Latency measurements typically looks like this:
```
function myOperation() {
   long startTime = system.time();

   try {
     doSomeUsefulStuff();
   } 
   finally {
     endTime = system.time() - startTime;
     metric.log(endTime);
   }
}
```
The latency is measured between the timing window, but if the JVM stall before entering the timing window, the latency measurement will be different to the "actual" latency due to the stalling occurring before the measurement window.

##### Coordinated Omission #####
Coordinated omission is the situation where for a latency measurement exercise, the load generator waits for a stalled server response before sending out another.
> Suppose our test tool sends 10 requests/sec and our system process each request within 1 millisecond, but after sometime say our system stalls for 10 seconds (for sake of simplicity say due to garbage collection), during this  '10 seconds stall' time our test tool has only send one request, as it is also stalled waiting for the response. This long operation has only been recorded once. But  in actuality during this 10 sec stall the system would have delayed 10 req/sec x 10 sec = 100 requests, but this was not recorded by the testing tool as the testing tool was waiting for the first request.

##### JVM Stalling #####
JVM may stall during garbage collection of "tenured" long lived objects, with the duration of the stalling proportion to the size of the collection of tenured objects.

![Java Heap Allocation Diagram](https://user-images.githubusercontent.com/22364805/43820188-ba29f744-9b0f-11e8-9583-f42da2d5add8.png)

Approximate GC Stall Time (JVM Heap vs Time):
* 2 GB : 15 sec
* 4 GB : 30 sec
* 10 GB : 90 sec

Since GC behavior of JVM is not deterministic (nor controllable), you'll have situation where GC operations takes longer the bigger the heap allocated for the JVM.

#### Establishing Requirements ####
Depending on application, there might be multiple service level expectations. Example for 
* Pacemakers (HARD realtime):
  * Goal: Keep Heart Beating
  * Uptime of 99.9% IS NOT GOOD ENOUGH
  * Having a good P50 and standard deviation IS NOT RELEVANT
  * Worst case is all that matters
* Interactive Applications (SOFT realtime):
  * Goal: Fast / Snappy enough to retain customers
  * Establish a statistical distribution of the service level expectations
    * P50 < 20ms
    * P90 < 50ms
    * P99.9 < 500ms
    * P100 < 2000ms

###### Mitigation Strategies ######
There several strategies to keep stalling time to a minimum:
* Use JVM with reasonable heap allocated (2 to 3 GB), and spin up more JVM to serve the design traffic
* Allocate enough heap so that JVM never needs to GC tenured objects over the critical period of the application. e.g. Trading Software allocated enough heap to not need GC over the open trading window. Then JVM are restarted at the end of the trading day.

#### Load Testing for Data Collection ####
Most service level expectation is under the condition of completely random, uncoordinated nature of real-world traffic. Load testing should not use "ideal" conditions of regular, coordinated requests.


#### Reference ####
[How Not to Measure Latency](https://www.azul.com/files/HowNotToMeasureLatency_LLSummit_NYC_12Nov2013.pdf)
[Your Load Generator is Probably Lying to You](http://highscalability.com/blog/2015/10/5/your-load-generator-is-probably-lying-to-you-take-the-red-pi.html)
