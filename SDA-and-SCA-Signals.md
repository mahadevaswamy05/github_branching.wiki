
**SDA**  
The Serial data line (SDA) pins are used by the I2C module to control the I2c bus line. 


**SCL**  
The Serial clock line(SCL) is used to synchronize all data transfers over the I2C bus. 

They are both bi-directional and assure the communication between the network devices through the SDA and SCL signals(fig 1). as can be observed, the communication signals are characterized by the start bit, the 7 bits(b6-b0) I2c Device address, the RD/nWR bit associated with a master-slave read or write operations signaling, the ACKNOWLEDGE bit, the 8(D7..D0) data bits and the STOP bit.  

SCL Signal is an explicit clock signal on which the communication synchronizes and is imposed by the master unit. when the slave unit is not able to follow the clock rate given by the master a mechanism clock stretching is activated on the slave level.   

**Note:**
 
That Both the SDA and SCL inputs and outputs must be defined. must be assigned to the same pins. 



I2C protocol - **START and STOP**

I2C communication is initiated from the master device with an I2C start condition. If the bus is open, an I2C master may claim the bus for communication by sending an I2C START condition. To do this, the master device first pulls the SDA low and then pulls the SCL low. This sequence indicates that the master device is claiming the I2C bus for communication, forcing other master devices on the bus to hold their communication.
When the master device has completed its communication, it releases the SCL high and then releases the SDA high. This indicates an I2C STOP condition. This releases the bus to allow other masters to communicate or to allow for the same master to 11 communicate with another device.   

![Untitled Diagram drawio (21)](https://user-images.githubusercontent.com/106074838/215311332-33cd35b5-4e24-42cf-ad3b-55ffe06d9c61.png)

                 fig:1 for the START and STOP  

  
  
I2C -Protocal - **Logicl ones and zeros**  

I2C uses a sequence of ones and zeros for its serial communication. SDA is used for the data bits while SCL is the serial clock that times the bit sequence.   
A **logical one** is sent when the SDA releases the line, allowing the pull-up resistor to pull the line to a high level.  
A **logical zero** is sent when SDA pulls down on the line, setting a low level near the ground.  


The ones and zeros are received when SCL is pulsed. For a valid bit, SDA does not change between a rising edge and the falling edge of SCK for that bit. If SDA changes between the rising and falling edges of the SCL, this may be interpreted as a STOP or START condition on the I2C bus.  

![Untitled Diagram drawio (22)](https://user-images.githubusercontent.com/106074838/215311835-4c21c150-1065-4846-aaad-0dd335231212.png)

                 fig:2 for the Logical ones and zeros 

  
    
I2C - Protocol - **Timing Diagram** 

 The I2C protocol is broken up into frames. Communication starts from the master device with an address frame. The address frame is followed by one or more data frames consisting of one byte. Each frame also has an acknowledge bit to ensure that the slave device or the master device has received communication.
  


          fig:3 for the Timing Diagram 
 

I2C - Protocal - **Timing Diagram with Start Condition** 

At the beginning of the address frame, the master device initiates a START condition. First, the master device pulls SDA low, and then it pulls SCL low for the START. This allows the master device to claim the bus without contention from other master devices on the bus.  



         fig :4  for the Timing Diagram with Start Conditions 



 









