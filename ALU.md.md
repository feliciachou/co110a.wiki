# The Arithmetic Logic Unit ( ALU )

The specifications of the adder chips presented so far were generic, meaning that they hold for any computer. In contrast, this section describes an ALU that will later become the centerpiece of a specific computer platform called Hack. At the same time, the principles underlying the design of our ALU are rather general. Further, our ALU architecture achieves a great deal of functionality using a minimal set of internal parts. In that respect, it provides a good example of an efficient and elegant logic design.

The Hack ALU computes a fixed set of functions out ¼ fi(x,y) where x and y are the chip’s two 16-bit inputs, out is the chip’s 16-bit output, and fi is an arithmetic or logical function selected from a fixed repertoire of eighteen possible functions. We instruct the ALU which function to compute by setting six input bits, called control bits, to selected binary values. The exact input-output specification is given in figure 2.5, using pseudo-code.
Note that each one of the six control bits instructs the ALU to carry out a certain elementary operation. Taken together, the combined effects of these operations cause the ALU to compute a variety of useful functions. Since the overall operation is driven by six control bits, the ALU can potentially compute 26 ¼ 64 different functions. Eighteen of these functions are documented in figure 2.6.

We see that programming our ALU to compute a certain function fi(x,y) is done by setting the six control bits to the code of the desired function. From this point on, the internal ALU logic specified in figure 2.5 should cause the ALU to output the value fi(x,y) specified in figure 2.6. Of course, this does not happen miraculously, it’s the result of careful design.

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20055111.png)  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20055121.png)  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20055133.png)  
![](https://github.com/feliciachou/co110a/raw/master/pictures/ALU.jpg)

Source Data : 
[ALU {HDL}](https://github.com/feliciachou/co110a/wiki/week4.md#alu) 
[ALU](https://b1391bd6-da3d-477d-8c01-38cdf774495a.filesusr.com/ugd/44046b_f0eaab042ba042dcb58f3e08b46bb4d7.pdf)