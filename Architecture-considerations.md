[COMPLETE from persentation 14]

We need to keep revise our strategy. things change over time.

1. Is my arch. using the best resources? 
  * Are there better suited instance types?
  * Should we use a managed service?

2. Is it resilient
  * are there single points of failure?
  * can it recover from disaster?
  * is it self-healing?

3. Can we remove tight dependencies between components in this arch.?
  * Microservices
  * Decoupling 

4. is it scalable? 
can it go from 100 users to 1m users

What instances you should use? see /ec2/instances-types/


### Best practices 
  1. enalbe scalability 
  2. automate your env.
  3. use disposable resoruces
  4. Loosely couple your components 
  5. design services, not servers
  6. choose the right db 
  7. avoid single points of failure
  8. optimize for cost
  9. use caching
  10. Secure your infrastructure at every layer