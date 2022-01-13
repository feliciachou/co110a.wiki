Hierarchy of sequential chips:
*  Data-flip-flops (DFFs)
*  Registers (based on DFFs)
*  Memory banks (based on registers)
*  Counter chips (also based on registers)
# Data-Flip-Flop
#### DFF
The most elementary sequential device that we present—the basic component from which all memory elements will be designed—is the data flip-flop gate. A DFF gate has a single-bit input and a single-bit output, as follows:  

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20074410.png)

Like Nand gates, DFF gates enter our computer architecture at a very low level. Specifically, all the sequential chips in the computer (registers, memory, and counters) are based on numerous DFF gates. All these DFFs are connected to the same master clock, forming a huge distributed ‘‘chorus line.’’ At the beginning of each clock cycle, the outputs of all the DFFs in the computer commit to their inputs during the previous time unit. At all other times, the DFFs are ‘‘latched,’’ meaning that changes in their inputs have no immediate effect on their outputs. This conduction operation effects any one of the millions of DFF gates that make up the system, about a billion times per second (depending on the computer’s clock
frequency). 
Hardware implementations achieve this time dependency by simultaneously feeding the master clock signal to all the DFF gates in the platform. Hardware simulators emulate the same effect in software. As far as the computer architect is concerned, the end result is the same: The inclusion of a DFF gate in the design of any chip ensures that the overall chip, as well as all the chips up the hardware hierarchy that depend on it, will be inherently time-dependent. These chips are called sequential, by definition.

The physical implementation of a DFF is an intricate task, and is based on connecting several elementary logic gates using feedback loops (one classic design is based on Nand gates alone). In this book we have chosen to abstract away this complexity, treating DFFs as primitive building blocks. Thus, our hardware simulator provides a built-in DFF implementation that can be readily used by other chips.

![](https://upload.wikimedia.org/wikipedia/commons/6/69/D-FlipFlop_%284-NAND%2C_1-NOT%29.PNG)  
![](https://www.electrically4u.com/wp-content/uploads/2020/10/truth-table-of-D-flip-flop.png)  

# Registers
## Bit & Register
A single-bit register, which we call Bit, or binary cell, is designed to store a single bit of information (0 or 1). The chip interface consists of an input pin that carries a data bit, a load pin that enables the cell for writes, and an output pin that emits the current state of the cell. The interface diagram and API of a binary cell are as follows:  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20074421.png)  
The API of the Register chip is essentially the same, except that the input and outputpins are designed to handle multi-bit values:  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20074443.png)  
The Bit and Register chips have exactly the same read/write behavior:  
Read: To read the contents of a register, we simply probe its output.  
Write: To write a new data value d into a register, we put d in the in input andassert (set to 1) the load input. In the next clock cycle, the register commits to the new data value, and its output starts emitting d.  
![](https://nand2tetris-hdl.github.io/img/bit.png)
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTuhFfao3rG1PFE2cSuCCuO1ycDTsnFNvKHIPuKJjY5Rt4pFiwWKdkOUgz6XzLw2wLT61w&usqp=CAU)  
[Bit](https://nand2tetris-hdl.github.io/#bit)
[Register](https://nand2tetris-hdl.github.io/#reg)
[Bit {HDL}](https://github.com/feliciachou/co110a/wiki/week5.md#bit)
[Register {HDL}](https://github.com/feliciachou/co110a/wiki/week5.md#register)

# Memory
## RAM 
A direct-access memory unit, also called RAM, is an array of n w-bit registers, equipped with direct access circuitry. The number of registers (n) and the width of each register (w) are called the memory’s size and width, respectively. We will now set out to build a hierarchy of such memory devices, all 16 bits wide, but with varying sizes: RAM8, RAM64, RAM512, RAM4K, and RAM16K units. All these memory chips have precisely the same API, and thus we describe them in one parametric diagram:  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20074457.png)  

Read: To read the contents of register number m, we put m in the address input. The RAM’s direct-access logic will select register number m, which will then emit its output value to the RAM’s output pin. This is a combinational operation, independent of the clock.
Write: To write a new data value d into register number m, we put m in the address input, d in the in input, and assert the load input bit. This causes the RAM’s direct-access logic to select register number m, and the load bit to enable it. In the next clock cycle, the selected register will commit to the new value (d), and the RAM’s output will start emitting it.

* ### RAM8
![](https://nand2tetris-hdl.github.io/img/ram8.png)  
[RAM8](https://nand2tetris-hdl.github.io/#ram8)
[RAM8 {HDL}](https://github.com/feliciachou/co110a/wiki/week5.md#ram8)

* ### RAM64
[RAM64](https://nand2tetris-hdl.github.io/#ram64)
[RAM64 {HDL}](https://github.com/feliciachou/co110a/wiki/week6.md#ram64)

* ### RAM512
[RAM512](https://nand2tetris-hdl.github.io/#ram512)
[RAM512 {HDL}](https://github.com/feliciachou/co110a/wiki/week6.md#ram512)

* ### RAM4K
[RAM4K](https://nand2tetris-hdl.github.io/#ram4K)
[RAM4K {HDL}](https://github.com/feliciachou/co110a/wiki/week6.md#ram4k)

* ### RAM16K
![](https://nand2tetris-hdl.github.io/img/ram16k.png)  
[RAM16K](https://nand2tetris-hdl.github.io/#ram16K)
[RAM16K {HDL}](https://github.com/feliciachou/co110a/wiki/week6.md#ram16k)

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20074549.png)

# Counter
### PC

Although a counter is a stand-alone abstraction in its own right, it is convenient to motivate its specification by saying a few words about the context in which it is normally used. For example, consider a counter chip designed to contain the address of the instruction that the computer should fetch and execute next. In most cases, the counter has to simply increment itself by 1 in each clock cycle, thus causing the computer to fetch the next instruction in the program. In other cases, for example, in ‘‘jump to execute instruction number n,’’ we want to be able to set the counter to n, then have it continue its default counting behavior with n þ 1, n þ 2, and so forth. Finally, the program’s execution can be restarted anytime by resetting the counter to 0, assuming that that’s the address of the program’s first instruction. In short, we need a loadable and resettable counter.
With that in mind, the interface of our Counter chip is similar to that of a register, except that it has two additional control bits labeled reset and inc. When inc=1, the counter increments its state in every clock cycle, emitting the value out(t)= out(t-1)+1. If we want to reset the counter to 0, we assert the reset bit; if we want to initialize it to some other counting base d, we put d in the in input and assert the load bit. The details are given in the counter API, and an example of its operation is depicted in figure 3.5.

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20074511.png)
![](https://nand2tetris-hdl.github.io/img/pc.png)  
[PC](https://nand2tetris-hdl.github.io/#pc)
[PC {HDL}](https://github.com/feliciachou/co110a/wiki/week6.md#pc)

**Flip-Flop DFF** gates can be implemented from lower-level logic gates like those built in chapter 1. However, in this book we treat DFFs as primitive gates, and thus they can be used in hardware construction projects without worrying about their internal implementation.
**1-Bit Register (Bit) **The implementation of this chip was given in figure above.
**Register** The construction of a w-bit Register chip from 1-bit registers is straightforward. All we have to do is construct an array of w Bit gates and feed the register’s load input to every one of them.
**8-Register Memory (RAM8)** An inspection of figure above may be useful here. To implement a RAM8 chip, we line up an array of eight registers. Next, we have to build combinational logic that, given a certain address value, takes the RAM8’s in input and loads it into the selected register. In a similar fashion, we have to build combinational logic that, given a certain address value, selects the right register and pipes its out value to the RAM8’s out output. Tip: This combinational logic was already implemented in chapter 1.
**n-Register Memory** A memory bank of arbitrary length (a power of 2) can be built recursively from smaller memory units, all the way down to the single register level. This view is depicted in figure above Focusing on the right-hand side of the figure, we note that a 64-register RAM can be built from an array of eight 8-register RAM chips. To select a particular register from the RAM64 memory, we use a 6-bit address, say _xxxyyy_. The MSB xxx bits select one of the RAM8 chips, and the LSB _yyy_ bits select one of the registers within the selected RAM8. The RAM64 chip should be equipped with logic circuits that effect this hierarchical addressing scheme.
**Counter** A w-bit counter consists of two main elements: a regular w-bit register, and combinational logic. The combinational logic is designed to (a) compute the counting function, and (b) put the counter in the right operating mode, as mandated by the values of its three control bits.

Source Data :  
[SequentialLogic](https://b1391bd6-da3d-477d-8c01-38cdf774495a.filesusr.com/ugd/44046b_862828b3a3464a809cda6f44d9ad2ec9.pdf)
[HDL API & Gate Design Reference](https://nand2tetris-hdl.github.io/)