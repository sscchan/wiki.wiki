### Latency ###
#### Measure Latency & Coordinated Omission ####
##### JVM Stalling #####
JVM may stall during garbage collection of "tenured" long lived objects, with the duration of the stalling proportion to the size of the collection of tenured objects.

Approximate GC Stall Time (JVM Heap vs Time):
* 2 GB : 15 sec
* 4 GB : 30 sec
* 10 GB : 90 sec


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

#### Load Testing for Data Collection ####
Most service level expectation is under the condition of completely random, uncoordinated nature of real-world traffic. Load testing should not use "ideal" conditions of regular, coordinated requests.


#### Reference ####
[How Not to Measure Latency](https://www.azul.com/files/HowNotToMeasureLatency_LLSummit_NYC_12Nov2013.pdf)
