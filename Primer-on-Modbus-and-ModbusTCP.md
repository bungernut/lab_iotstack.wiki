Modbus is a legacy communication standard, developed in 1979, that is still widly used today by microcontroller systems. The standard has "servers" serve modbus requests to "clients" that want the data. In that case the instruments are the "servers" and the computer running NodeRed is the "client". We prefer to use ethernet devices on a private network to connect servers/instruments to the clients/NodeRed. It may be confusing since we often run NodeRed on a "server" which does lots of other "server" things like run NodeRed and other services, runs dhcpd and firewall, and acts as a gateway to the internet. 

# About Modbus
Modbus has two different types of native data. Either bits or registers. 
## Bits
Bits are binary 0 or 1. 
## Registers
Registers are 16bit numbers that can be used to represent the data like voltage, temperatures, etc. 

# About Data Types
Often the data being served over modbus is something more complex than a 16bit register and needs to be interpreted. In theory 16bit can represent $2^16$ (0-65539) unique values. There are many data-typed that can be interpreted from that, however in many cases the data represented needs more precision than 16bit and multiple registers are used to save one data-value, for example a voltage or temperature. Here are a couple of common data types used:
* Uint16: 0 to 65539
* Int16: -32767 to 32767
* Uint32:
* Int32
* float32:


### Read More:  
[Wikipedia: Modbus](https://en.wikipedia.org/wiki/Modbus)  
[Wikipedia: Endianness](https://en.wikipedia.org/wiki/Endianness)  

