* Totally different idea of using the residual power( the UPS type power supply) to flush out all the data on the RAM to the NVM so that it can restart from where it left off.
* Quoting - "whole-system  persistence  as  the  best  programming  model  for  using NVRAM"
* So instead of storing the system memory like in certain break-points, it stores ONLY ON FAILURE.
* User level persistent heap - 
```
H.  Volos,  A.  J.  Tack,  and  M.  M.  Swift.    Mnemosyne:  lightweight
persistent memory.   In
Proceedings of the International Conference
on Architectural Support for Programming Languages and Operating
Systems (ASPLOS)
, pages 91–104, Newport Beach, CA, Mar. 2011
```
claim is WSP is 13x better than above.
* Main motivation is to persist data from the DB in large servers. 
* They only mention "Power Outages", this is different from a Disk breakdown as there is no hardware to PUSH it to the NVM technically.
* Battery-backed NVRAMS, SCM (PCM), Battery-free NVDIMMs are the debated memory alternatives. First obviously requires batteries, second is not yet ready for production and third is the proposed one. The latter has a FLASH and a DRAM which when signalled all the data from the DRAM (which only exists here) to the FLASH.