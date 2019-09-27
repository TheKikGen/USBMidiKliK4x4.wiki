First, you must install MIDI-OX on your PC. You will find this software here : http://www.midiox.com/


Connect the board to an USB port, and launch MIDI-OX.
You should see the USB Midi Klik 4x4 in the MIDI Devices

image.png

To configure with SYSEX, you must choose the MIDI Output  "USB MIDIKlik 4x4"  being the first port as port 2-4 don't understand sysex (this is an optimization avoiding to  listen midi sysex on all of the 4 USB ports).
Note : Don't forget that even if you have 4 USB port, you have only 3 hardware midi jacks.

Then open the Sysex View (Menu View->SysEx...)
image.png
image.png

Now we can start sending SYSEX.

First, we are going to change the USB Product ID & Vendor ID to let think the MPC Live it is an Akai interface :
The Sysex msg format is 

F0 77 77 78 <func id = 0x0C> <n1n2n3n4 = Vendor Id nibbles> <n1n2n3n4 = Product Id nibbles> F7
Vendor ID / Product ID of the Live internal midi interface are  (hexadecimal values) :
=> Vendor Id:  09E8
=> Product Id: 003B

So the sysex msg will be :
F0 77 77 78 0C 00 09 0E 08 00 00 03 0B F7
Then we must also to change the Product String as it is checked by the standalone software of the MPC Live :
The sysexe msg has the following format :
   F0 77 77 78 <func id = 0x0b> <USB Midi Product name > F7
=> Product string is  "MPC Live Controller". The string must be converted to hexadecimal values :
"4D 50 43 20 4C 69 76 65 20 43 6F 6E 74 72 6F 6C 6C 65 72"

So the final sysexe msg will be :
F0 77 77 78 0B 4D 50 43 20 4C 69 76 65 20 43 6F 6E 74 72 6F 6C 6C 65 72  F7
Copy/Paste both messages into the sysex CommandWindows :
image.png
then send the full message :
image.png

. Quit MIDI-OX, then unplug / replug the board into the USB port of your PC. Wait 2 sec.
. Open MIDI-OX again and you should see a "new" interface named "MPC Live Controller" in the MIDI Devices window.
. Unplug the board, and plug it into your MPC Live USB. Switch on or reboot the MPC Live (or open a new project). 
=> You will be able to select port C and D on a midi track now. 

Full msg for easy copy paste :

F0 77 77 78 0C 00 09 0E 08 00 00 03 0B F7 F0 77 77 78 0B 4D 50 43 20 4C 69 76 65 20 43 6F 6E 74 72 6F 6C 6C 65 72 F7


Have fun.
