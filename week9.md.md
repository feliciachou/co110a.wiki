# MEMORY
```
DMux4Way(in=load, sel=address[13..14], a=loadram1, b=loadram2, c=loadscreen, d=loadkbd);
Or(a=loadram1, b=loadram2, out=loadram);
RAM16K(in=in, load=loadram, address=address[0..13], out=ramout);
Screen(in=in, load=loadscreen, address=address[0..12], out=scrout);
Keyboard(out=kbout);
Mux4Way16(a=ramout, b=ramout, c=scrout, d=kbout, sel=address[13..14], out=out);

```

![](https://pic2.zhimg.com/80/v2-5f812aa44936e308f1dc52a043b88855_1440w.jpg)
# COMPUTER
```
ROM32K(address=pc, out=instruction);
CPU(inM=memOut, instruction=instruction, reset=reset, outM=outM, writeM=writeM, addressM=addressM, pc=pc);
Memory(in=outM, load=writeM, address=addressM, out=memOut);
```
![](https://zhangruochi.com/Computer-Architecture/2019/06/03/9.png)
reference code for :
[Memory](https://github.com/havivha/Nand2Tetris/blob/master/05/Memory.hdl)
[Computer](https://github.com/havivha/Nand2Tetris/blob/master/05/Computer.hdl)