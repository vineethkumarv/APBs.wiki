 
### How `pprot` and `pstrb` are useful?    
  
**Significance of PPROT**

* Slave has registers and locations but not everybody can access all the locations, we can decide who could have permission to access.  
* Slave is like a lock, the Master needs to give a correct key to the slave to access or overwrite those particular locations. so if we are trying to access a secured location, we need to be clear about the secure transfer. This makes particular locations protected.
* If we transfer to a location in a slave, If that address is secure then the master donot have access then it gives Slave Error. 
* When the CPU decides to read or write data from Slave then that command reaches the Bridge using AXI protocol and from the bridge, it will reach the slave using APB protocol.

             [2]    [1]   [0]
        Ex:   1      0     1 
   
* It's trying to do privileged access to a secured location which has instructions in that.
* In previous versions of APB the data is not much secured,there were few issues like all the addresses have same importance but using pprot we can restrict access to memory locations.
* It helps in generating a slave error in case of illegal access to the specified address as we can divide the memory addresses for special access and normal access this makes the communication binded with security.  

**Significance of PSTRB**    

* Generally write strobe signal is used during write operation to select particular byte while writing the data from master to slave.  
* `pstrb` is a four bit in which each bit represents the validity of a byte data in the transfer.   
* If write data bus to be valid completely without `pstrb` signal then entire 4 bytes(32 bits)of data should be transmitted so which consumes more power electrically, so by using `pstrb` signal we can represent the entire 32 bit data with 4 bits by selecting the 4 bytes so that we can reduce the power and also we can reduce number of toggles.
* below figure shows how `pstrb` represents the data while a transfer.    
    
 ![image](https://user-images.githubusercontent.com/113413253/206147067-b52d73e6-0810-4c43-aab8-fb24ae2a7b02.png)  

     Fig.1 pstrb 


 

### In what cases `pslverr` goes high?  
* pslverr is set only at the last cycle of data transfer      


So now let us consider a master and slave. We will select slave using **PSEL** and check **PENABLE** and then **PREADY= 1** and then slave is ready. Let's say we are doing write operation, so master will send the data to slave and that data will come to slave when **PREADY=1**,**PENABLE=1** and **PSEL=1**, and at that time we can see in the timing diagrams that slave takes some time for **PSLVERR** which occurs at the same time. When **PSEL=1** and **PENABLE=1** that's the time when slave captures the data. So what will the possible things that cause an error?

 * **When we are trying to write into a location which is only readable(Read only).**  
 If an address is of instruction type, set by **`pprot`** signal,it can only be read but if you try to write to such address then **`pslverr`** goes high

 * **The location is protectable and everybody doesn't have permissions to write into the particular location.**   
   The slave memory that has a privileged addresses need pprot[0] to be HIGH instead if we have a normal access then error arises. 

* **The slave which is trying to read from an address doesn't belong to that slave.**  
  If the `paddr`  is out of range of a slave memory partition whose pselx has been selected then error arises.

* It is recommended, but not mandatory, that you drive PSLVERR low when it is not being sampled. That is, when any of **PSEL**, **PENABLE**, or **PREADY** are **LOW**.

### How can we make continuous read/write operation with a single slave?   
     
* By default the master is in an idle state,where all the signals `psel`= 0 and `penable` = 0 ans `pwrite` = 0,at T1. 
* At the clock T2, when `psel` = 1,` pwrite`= 1 and `penable `= 0, it is called setup state and this state address and first data is available which is needed to transfer.  
  
![image](https://user-images.githubusercontent.com/113414009/206163394-44bbbbc5-65f2-49f6-acfe-9ac50e1b518b.png)
  
                    Fig.2.Write with no wait state

 
* At clock T3, `psel`= 1, `pwrite`= 1,`penable` = 1, it is called access state. If the `pready`= 1, then first data is transferred in the same clock cycle of `pready` = 1.
* As per protocol If the second data is not available then it comes back to an idle state and `psel` = 0, `penable`= 0.But if data is available then it comes back to the setup state and `psel `= 1,`pwrite` = 1 and `penable` = 0.So at T3 the state is setup state and 2nd data is available to transfer. At T4, state goes to access state and `psel`= 1,`pwrite` = 1 and `penable` = 1 and if `pready` = 1 the second data transfer at same cycle of `pready` = 1.  
* So for first data transfer we need 2 clock cycle but if continuous 2nd data is available the for 2nd data transfer we needed 1 clock cycle between 1st data to 2nd data.  

### When do we say that a transfer is finished?   
* When `pelsx` is HIGH and `penable` is LOW then it is said to be in SETUP STATE.Here all the input signals are sampled.   
* When `pelsx` is HIGH and `penable` is HIGH then it is said to be in ACCESS STATE,where the transfer of data starts from master to slave(write) or from slave to master (read).  
* Depending on `pready` signal we can say that our transfer has finished.In ACCESS STATE ,the transfer is started and finished by the end of that clock cycle where `pready ` is HIGH.   
* Transfer starts when.`pselx = 1`,and `penable`= 1.  
* Transfer ends when.`pselx = 1`, `penable`= 1, `pready` = 1.   
     
###  Why is it recommended to limit number of slaves to 16?     
 Actually there is no limit for number of slaves,the only limit in APB protocol is that each device must occupy a whole multiple of 1kB.But the main issue comes when the design is implemented as each slave has it's own electrical signal to be generated we represent that using one hot encoding.As each bit represents a slave it would be easy and saves power while generating `pselx` and interference may occur within the magnetic and electrical fields produced by the wires being adjacent.

### Why don't we have multiple slave selects to be high at a time?  
APB protocol is designed in such a way that one master can communicate with only one slave at a time. For an instance we can assume two slaves in which one is selected for write operation and the other to read data from it. If both the slaves are ready(PREADY=1) at the same time it still comes down to a point that only one of the operations to be done as the master has only PWDATA signal which is of 32 bit.As arbitration is not allowed in APB protocol we cannot have multiple slaves selected at a time.




