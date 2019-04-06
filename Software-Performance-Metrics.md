### Latency ###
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
