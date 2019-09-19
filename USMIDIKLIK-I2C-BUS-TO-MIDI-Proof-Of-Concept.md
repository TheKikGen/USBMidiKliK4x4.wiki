I started a POC to connect several USBMidiKlik 3x3 to build a 12x12 sharing the same routing engine, and I'm thinking about doing that with the 2 wires Bus I2C.

* The master is the only one connected to USB
* All slaves board are connected to the I2C bus, no USB 

The logic :

- When a midi message is addressed to a serial port not being the master's local ones (Serial 1,2,3), the message is routed to the right board via I2C.  

- The master routine engine indicates to what port the message must be sent.







TO BE CONTINUED


