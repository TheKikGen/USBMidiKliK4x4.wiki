
***
<img height="550"  border="0" src="https://github.com/TheKikGen/USBMidiKliK4x4/blob/BUS-MODE-I2C/doc/USBMIDIKLIK-I2C-BUS-MODE.jpg?raw=true"  />

Since several weeks, I'm working on a deep evolution of USBMidiKlik for the STM32F103 platform.
It consist in connecting 5 boards, each hosting a Bluepill , to aggregate them to a one virtual 15x15 ports interface.

To do that, I use a quite simple bus : the I2C. One advantage of it, is that it works with only 2 wires (1 for the clock, 1 for the data), and stays reliable on short distance.

Some points about the design :

* The master is the only one connected to USB.
* All slave boards are connected to the I2C bus, no USB and manage serial midi only (jacks in / out )
* Master has a fixed address on the bus (no 4)
* Slaves Ids start from 5 to 8
* The master collects all midi messages from the slaves in a fast loop
* Slaves apply routing rules, being synchronized from the master at the boot time to avoid stressing the master. This allows to pass a "pre-routed" messages to the master.
* Slaves are aware of the USB state, and can switch in a pure midi jack serial routing (cf Intelligent thru)
* All routing engine capabilities are preserved in the bus version (merge, split, filter,...)
* The board can work is a "busless" mode as a usual usb midi 3x3 interface

The logic :

- When a midi message is addressed to a serial port not being the master's local ones (Serial 1,2,3), the message is routed to the right board via I2C.  For example if a software on a computer want to send to MIDI OUT 4, that will be translated into "send to midi out 1 of the device #2".
- The logic is almost the same for MIDI IN.  For example, if a midi keyboard sends notes to MIDI IN 5, the messages will pass thru the slave routing engine to determine the target. If the target is not a slave local serial, the pre-routed message will be sent to the master for dispatching to another slave connected on the BUS.


- The master routine engine indicates to what port the message must be sent.







TO BE CONTINUED


