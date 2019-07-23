1. Abstract   
1. **->** Basic concept:
* Specific data, if persisted in the memory is helpful when (in case) the servers/processors crash. Thus, future memory units will have an extra unit of the memory included in their units which can persist memory even without a power supply. 
* Though there are many ways to achieve this, all of them have certain drawbacks like; wastage of CPU cycles to maintain persistency, flushing caches "eagerly" to achieve persistency. 

**->** Lazy persistency(LP) is a _software persistency techinique_ where the caches send dirty blocks to the persistent memory(PM).  
**->** (Somehow) (Quoting) There are no additional writes to the PM, no decrease in write endurance, and no performance degradation from cache line flushes and barriers.
**->** This paper talks about how LP can be applied to loop based kernels (popular in scientfic computing).  
**->** Claimed better than "Eager persistency".

      
  
  

**->** Main point that keeps arising is that software must be written with "failure safety in mind". This can be about the compiler OR allow the user to decide where the memory allocation must happen. The second is not ideal. Thus all the software parts of the alteration must happen in the compiler part which is such that the user doesnt need to decide where the memory goes. Allowing the compiler to handle this responsibility has its advantages as the compiler has access to a LOT of data about the data. The compiler can understand which is an essential data object and which isnt wrt to having failure safety.

**->**