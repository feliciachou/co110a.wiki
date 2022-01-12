# Multi-Way Or
#### OR8WAY
An n-way Or gate outputs 1 when at least one of its n bit inputs is 1,and 0 otherwise. Here is the 8-way variant of this gate:

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20043829.png)  
![](https://nand2tetris-hdl.github.io/img/or8.png)  
[OR8Way{HDL}](https://github.com/feliciachou/co110a/wiki/week2.md#or8way-gate)
[OR8Way](https://nand2tetris-hdl.github.io/#or8)

# Multi-Way/Multi-Bit Multiplexor
#### MUXWay
An m-way n-bit multiplexor selects one of m n-bit input buses and outputs it to a single n-bit output bus. The selection is specified by a set of k control bits, where k ¼ log2 m. Figure 1.10 depicts a typical example.
The computer platform that we develop in this book requires two variations of this chip: A 4-way 16-bit multiplexor and an 8-way 16-bit multiplexor:

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20043839.png) 
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20043848.png) 
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20043900.png)   
![](https://nand2tetris-hdl.github.io/img/mux4.png)
![](https://nand2tetris-hdl.github.io/img/mux8.png)  
[MUX4Way16{HDL}](https://github.com/feliciachou/co110a/wiki/week2.md#mux4way16-gate)  
[MUX8Way16{HDL}](https://github.com/feliciachou/co110a/wiki/week2.md#mux8way16-gate)  
[Mux4Way](https://nand2tetris-hdl.github.io/#mux4)
[Mux4Way16](https://nand2tetris-hdl.github.io/#mux416)
[Mux8Way](https://nand2tetris-hdl.github.io/#mux8)
[Mux8Way16](https://nand2tetris-hdl.github.io/#mux816)

# Multi-Way/Multi-Bit Demultiplexor
#### DMUXWay
An m-way n-bit multiplexor selects one of m nbit input buses and outputs it to a single n-bit output bus. The selection is specified by a set of k control bits, where k ¼ log2 m. Figure 1.10 depicts a typical
example.
The computer platform that we develop in this book requires two variations of this
chip: A 4-way 16-bit multiplexor and an 8-way 16-bit multiplexor:

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20045011.png) 
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20045021.png) 
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20045030.png) 

![](https://nand2tetris-hdl.github.io/img/dmux4.png)  
![](https://nand2tetris-hdl.github.io/img/dmux8.png)    
[DMUX4Way16{HDL}](https://github.com/feliciachou/co110a/wiki/week2.md#dmux4way-gate)  
[DMUX8Way16{HDL}](https://github.com/feliciachou/co110a/wiki/week2.md#dmux8way-gate)  
[DMux4Way](https://nand2tetris-hdl.github.io/#dmux4)
[DMux8Way](https://nand2tetris-hdl.github.io/#dmux8)  
Source Code :  
[Multi-WayVersionsofBasicGates](https://b1391bd6-da3d-477d-8c01-38cdf774495a.filesusr.com/ugd/44046b_f2c9e41f0b204a34ab78be0ae4953128.pdf)
[HDL API & Gate Design Reference](https://nand2tetris-hdl.github.io/)
