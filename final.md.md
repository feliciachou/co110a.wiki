# The Nand Gate

![](http://hyperphysics.phy-astr.gsu.edu/hbase/Electronic/ietron/nand.gif)

The starting point of our computer architecture is the Nand gate, from which all other gates and chips are built. The Nand gate is designed to compute the following Boolean function:

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20005123.png)

Throughout the book, we use ‘‘chip API boxes’’ to specify chips. For each chip, the API specifies the chip name, the names of its input and output pins, the function or operation that the chip effects, and an optional comment.

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20005533.png)

## Why we use NAND as the starting point of the computer architechture ?
The NAND gate and the NOR gate can be said to be universal gates since combinations of them can be used to accomplish any of the basic operations and can thus produce an inverter, an OR gate or an AND gate. The non-inverting gates do not have this versatility since they can't produce an invert.

![](http://hyperphysics.phy-astr.gsu.edu/hbase/Electronic/ietron/nand5.gif)

### What is a universal gate ?
A universal gate is a gate which can implement any Boolean function without need to use any other gate type.

###### Why The NAND and NOR gates are universal gates ?
In practice, this is advantageous since NAND and NOR gates are economical and easier to fabricate and are the basic gates used in all IC digital logic families.
In fact, an AND gate is typically implemented as a NAND gate followed by an inverter not the other way around!!
Likewise, an OR gate is typically implemented as a NOR gate followed by an inverter not the other way around!! 

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20010524.png)

And if you want to see the implementation of the NOR version you can click the link below in [ Nand Implementation ] 
Resource data :
[Nand2Tetris ](https://b1391bd6-da3d-477d-8c01-38cdf774495a.filesusr.com/ugd/44046b_f2c9e41f0b204a34ab78be0ae4953128.pdf)
[NandGate ](http://hyperphysics.phy-astr.gsu.edu/hbase/Electronic/nand.html)
[NandGate Operations](http://hyperphysics.phy-astr.gsu.edu/hbase/Electronic/nand.html#c4)
[Nand Implementation](http://www.uop.edu.pk/ocontents/Lec-10-universal%20gates.pdf)

