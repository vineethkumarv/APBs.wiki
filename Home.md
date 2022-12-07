refer this for clear understanding of APB  https://www.ijert.org/apb-bridge-based-on-amba-4.0    
**Why is APB bridge to AHB?**  
It is required to bridge the communication gap between low bandwidth peripherals on APB with the high bandwidth ARM Processors and/or other high-speed devices on AHB. This ensures that there is no data loss between AHB to APB or APB to AHB data transfers.  
The APB interface is not pipelined and is a simple, synchronous protocol. Every transfer takes at least two cycles to complete.    
The AXI (Advanced eXtensible Interface) to APB (Advanced Peripheral Bus) Bridge translates AXI4-Lite transactions into APB transactions. It functions as a slave on the AXI4-Lite interface and as a master on the APB interface. The AXI to APB Bridge main use model is to connect the APB slaves with AXI masters.

# More about APB   
**Why it is recommended to limit number of slaves to 16?**  
**How `pprot` and `pstrb` are useful?**  
**In what cases `pslverr` goes high?**  
* pslverr is set only at the last cycle of data transfer    

**How can we make continuous read/write operation with a single slave?**  
**When do we say that a transfer is finished?**    
* When `pelsx` is HIGH and `penable` is LOW then it is said to be in SETUP STATE.Here all the input signals are sampled.   
* When `pelsx` is HIGH and `penable` is HIGH then it is said to be in ACCESS STATE,where the transfer of data starts from master to slave(write) or from slave to master (read).  
* Depending on `pready` signal we can say that our transfer has finished.In ACCESS STATE ,the transfer is started and finished by the end of that clock cycle where `pready ` is HIGH.   
* Transfer starts when.`pselx = 1`,and `penable`= 1.  
* Transfer ends when.`pselx = 1`, `penable`= 1, `pready` = 1.    

**Why don't we have multiple slave selects to be high at a time?**



