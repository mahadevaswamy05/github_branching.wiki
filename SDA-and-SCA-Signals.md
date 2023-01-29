
**SDA**  
The Serial data line (SDA) pins are used by the I2C module to control the I2c bus line. 


**SCL**  
The Serial clock line(SCL) is used to synchronize all data transfers over the I2C bus. 

They are both bi-directional and assure the communication between the network devices through the SDA and SCL signals(fig 1). as can be observed, the communication signals are characterized by the start bit, the 7 bits(b6-b0) I2c Device address, the RD/nWR bit associated with a master-slave read or write operations signaling, the ACKNOWLEDGE bit, the 8(D7..D0) data bits and the STOP bit.  

SCL Signal is an explicit clock signal on which the communication synchronizes and is imposed by the master unit. when the slave unit is not able to follow the clock rate given by the master a mechanism clock stretching is activated on the slave level.   

**Note:**
 
That Both the SDA and SCL inputs and outputs must be defined. must be assigned to the same pins. 



***

I2C protocol - **START and STOP**

I2C communication is initiated from the master device with an I2C start condition. If the bus is open, an I2C master may claim the bus for communication by sending an I2C START condition. To do this, the master device first pulls the SDA low and then pulls the SCL low. This sequence indicates that the master device is claiming the I2C bus for communication, forcing other master devices on the bus to hold their communication.
When the master device has completed its communication, it releases the SCL high and then releases the SDA high. This indicates an I2C STOP condition. This releases the bus to allow other masters to communicate or to allow for the same master to 11 communicate with another device.   

![Untitled Diagram drawio (21)](https://user-images.githubusercontent.com/106074838/215311332-33cd35b5-4e24-42cf-ad3b-55ffe06d9c61.png)

                 fig:1 for the START and STOP  

  
***

  
I2C -Protocal - **Logicl ones and zeros**  

I2C uses a sequence of ones and zeros for its serial communication. SDA is used for the data bits while SCL is the serial clock that times the bit sequence.   
A **logical one** is sent when the SDA releases the line, allowing the pull-up resistor to pull the line to a high level.  
A **logical zero** is sent when SDA pulls down on the line, setting a low level near the ground.  


The ones and zeros are received when SCL is pulsed. For a valid bit, SDA does not change between a rising edge and the falling edge of SCK for that bit. If SDA changes between the rising and falling edges of the SCL, this may be interpreted as a STOP or START condition on the I2C bus.  

![Untitled Diagram drawio (22)](https://user-images.githubusercontent.com/106074838/215311835-4c21c150-1065-4846-aaad-0dd335231212.png)

                 fig:2 for the Logical ones and zeros 


***

    
I2C - Protocol - **Timing Diagram** 

 The I2C protocol is broken up into frames. Communication starts from the master device with an address frame. The address frame is followed by one or more data frames consisting of one byte. Each frame also has an acknowledge bit to ensure that the slave device or the master device has received communication.
  

![timing diagram](https://user-images.githubusercontent.com/106074838/215314694-1c2c71dc-0135-4bbd-86a4-1611d5ee1671.png)


          fig:3 for the Timing Diagram 
 

***

I2C - Protocal - **Timing Diagram with Start Condition** 

At the beginning of the address frame, the master device initiates a START condition. First, the master device pulls SDA low, and then it pulls SCL low for the START. This allows the master device to claim the bus without contention from other master devices on the bus.  

    

![start_condition](https://user-images.githubusercontent.com/106074838/215314900-fb31f8a2-32a7-4b0f-b504-e6cfac15f77e.png)
  
  

         fig:4  for the Timing Diagram with Start Conditions 

***
I2C - Protocol - **Timing Diagram with Address Frame**  

Each I2C slave device has an associated I2C address. When the master device wants to communicate with a particular device it uses its device address to send or receive data in the following I2C frames. The I2C address consists of 7 bits and devices on the I2C should have a unique address on the bus. A 7-bit address would normally imply 2^7 (or 128) unique addresses. However, there are several reserved I2C addresses that limit the number of possible devices. The address is sent with the SDA as the data and SCL as the serial clock. With this information, you should be able to read through the I2C communication of a device and understand what is being sent back and forth between the master device and the slave device.

    
  
![Untitled Diagram drawio (25)](https://user-images.githubusercontent.com/106074838/215315901-c572b600-b9f8-4ef6-b960-85eb4b15092f.png)

  fig:5  for the Timing Diagram with Address Frame

***

I2C - Protocol - **Timing Diagram with Read/Write Condition**
 
Following the address is the read–write a bit. If this bit is 1, then the master is asking the slave device to read data from it. If this bit is 0, then the master is asking to write data to the slave device.  


  
 
![Untitled Diagram drawio (23)](https://user-images.githubusercontent.com/106074838/215315101-a16a6b32-debc-469c-a0e0-4525e6c0fe85.png)


  fig:6  for the Timing Diagram with Read/Write Condition 


***

I2C Protocol - **Timing Diagram With Address ACK**   

After any byte of communication between the master device and the slave device, one more bit is used to verify the communication was successful. At the end of the address byte communication, the slave device pulls down the SDA during the SCL pulse to indicate that it understood that it was being contacted by the master. This is known as an ACK or acknowledge bit. If this bit is high, then no slave device understood that it was being contacted and the communication was unsuccessful. If the bit is high, this is known as a NACK and there was no acknowledged bit.   

  
![addr_ack](https://user-images.githubusercontent.com/106074838/215314764-3ef49584-93b7-4530-be09-bb6529c9b045.png)

  
  
      fig:7  for the Timing Diagram With Address ACK
  

***

I2C -Protocol - **Timing Diagram with Data Frame**

The address frame is followed by one or more data frames. These frames are sent one byte at a time.

  
  
![data_frame](https://user-images.githubusercontent.com/106074838/215314838-27075850-4b5d-48fa-8b0d-11b1c29f9e9e.png)



       fig:8  for the Timing Diagram With Data Frame  
  
  
***

I2C -Protocol - **Timing Diagram with data frame ACK**  

After the data byte is transferred, there is another ACK. If the data byte is written to the device, then the slave device pulls the SDA low to ACK the transfer. If the data byte is a read from the device, the master pulls the SDA is low for an ACK to acknowledge the receipt of the data.  

    

  ![data_frame ack](https://user-images.githubusercontent.com/106074838/215314779-d6d23f66-6ab6-41ed-befb-a6dba3f764b2.png)

  
  
            fig:9  for the Timing Diagram With Data Frame with ACK 
  
   

***
  
I2C -Protocol - **Timing Diagram with STOP**  

After the communication is completed, the master issues an I2C STOP condition. SCL is first released and then SDA is released. This is the master indicating that the communication is completed and the I2C bus is released.
This is the basic setup for any I2C communication between the master device and the slave device. Communication may be comprised of more than on byte of data, and it may take a write and a read from the device to read any given device register.
  
   
  
![data_frame_stop](https://user-images.githubusercontent.com/106074838/215314854-015f69aa-cb76-4182-b1d0-049c0dd9202d.png)
 
  
            fig:10  for the Timing Diagram with STOP  

  
  
  

