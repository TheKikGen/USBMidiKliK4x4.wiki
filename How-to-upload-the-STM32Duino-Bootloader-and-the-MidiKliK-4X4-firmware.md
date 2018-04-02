How to upload the STM32Duino Bootloader 

You need to modify the board to enable the internal bootloader of the STM32F103.  To do that, start by unscrewing the front plate of the case, and remove the board from the case.

1/ Open the case by unscrewing the front plate
2/ Remove the board from the case
3/ You need to activate the "bootloader" internal mode of the STM32F103 chip. To do so, it is necessary to solder
a 10K resistor between ground and boot 1, and to set boot0 HIGH, by connecting the boot0 pin to VCC.

![](https://2.bp.blogspot.com/-_U-q-xgR0Y4/WsJDpHHo-TI/AAAAAAAAAOc/L_XSxEamwU4gKo7oD3WclUff1NpgJqj3wCLcBGAs/s1600/midi4x4-mod-motherboard.png)


