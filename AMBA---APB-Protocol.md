  
# More about APB   
###  Why is it recommended to limit number of slaves to 16?     
 Actually there is no limit for number of slaves,the only limit in APB protocol is that each device must occupy a whole multiple of 1kB  
  
### How `pprot` and `pstrb` are useful?  

### In what cases `pslverr` goes high?  
* pslverr is set only at the last cycle of data transfer      


So now let us consider a master and slave. We will select slave using **PSEL** and check **PENABLE** and then **PREADY= 1** and then slave is ready. Let's say we are doing write operation, so master will send the data to slave and that data will come to slave when **PREADY=1**,**PENABLE=1** and **PSEL=1**, and at that time we can see in the timing diagrams that slave takes some time for **PSLVERR** which occurs at the same time. When **PSEL=1** and **PENABLE=1** that's the time when slave captures the data. So what will the possible things that cause an error?

 * **When we are trying to write into a location which is only readable(Read only).**  
 If an address is of instruction type, set by **`pprot`** signal,it can only be read but if you try to write to such address then **`pslverr`** goes high

 * **The location is protectable and everybody doesn't have permissions to write into the particular location.**  

* **The slave which is trying to read from an address doesn't belong to that slave.**  

* It is recommended, but not mandatory, that you drive PSLVERR low when it is not being sampled. That is, when any of **PSEL**, **PENABLE**, or **PREADY** are **LOW**.

### How can we make continuous read/write operation with a single slave?    
* By default the master is in an idle state,where all the signals `psel`= 0 and `penable` = 0 ans `pwrite` = 0.  
* At the first clock, when `psel` = 1,` pwrite`= 1 and `penable `= 0, it is called set up state and this state address and first data is available which is needed to transfer.  
* At second clock, `psel`= 1, `pwrite`= 1,`penable` = 1, it is called access state. If the `pready`= 1, then first data is transferred in the same clock cycle of `pready` = 1.
* As per protocol If the second data is not available then it comes back to an idle state and `psel` = 0, `penable`= 0.  
   But if data is available then it comes back to the setup state and `psel `= 1,`pwrite` = 1 and `penable` = 0.So the third clock cycle the state is setup state and 2nd data is available to transfer. At Fourth clock cycle state goes to access state and `psel`= 1,`pwrite` = 1 and `penable` = 1 and if `pready` = 1 the second data transfer at same cycle of `pready` = 1.  
* So for first data transfer we need 2 clock cycle but if continuous 2nd data is available the for 2nd data transfer we needed 1 clock cycle between 1st data to 2nd data.  

### When do we say that a transfer is finished?   
* When `pelsx` is HIGH and `penable` is LOW then it is said to be in SETUP STATE.Here all the input signals are sampled.   
* When `pelsx` is HIGH and `penable` is HIGH then it is said to be in ACCESS STATE,where the transfer of data starts from master to slave(write) or from slave to master (read).  
* Depending on `pready` signal we can say that our transfer has finished.In ACCESS STATE ,the transfer is started and finished by the end of that clock cycle where `pready ` is HIGH.   
* Transfer starts when.`pselx = 1`,and `penable`= 1.  
* Transfer ends when.`pselx = 1`, `penable`= 1, `pready` = 1.    

### Why don't we have multiple slave selects to be high at a time?



