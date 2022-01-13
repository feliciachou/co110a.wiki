# Computer Architechture

The specific computer we will build, called Hack, has two important virtues. On the one hand, Hack is a simple machine that can be constructed in just a few hours, using previously built chips and the hardware simulator supplied with the book. On the other hand, Hack is sufficiently powerful to illustrate the key operating principles and hardware elements of any general-purpose computer. Therefore, building it will give you an excellent understanding of how modern computers work at the low hardware and software levels.  

## The Hack Hardware Platform: Specification

* Central Processing Unit (CPU)  
The CPU of the Hack platform is designed to execute 16-bit instructions according to the Hack machine language specification. The Hack CPU expects to be connected to two separate memory modules: an instruction memory, from which it fetches instructions for execution, and a data memory, from which it can read, and into which it can write, data values.

* Instruction Memory
The Hack instruction memory is implemented in a direct-access Read-Only Memory device, also called ROM. The Hack ROM consists of 32K addressable 16-bit registers 
* Input / Output
Access to the input/output devices of the Hack computer is made possible by the computer’s data memory, a read-write RAM device consisting of 32K addressable 16-bit registers. In addition to serving as the computer’s general-purpose data store, the data memory also interfaces between the CPU and the computer’s input/output devices, as we now turn to specify.   
In order to facilitate interaction with a user, the Hack platform can be connected to two peripheral devices: a screen and a keyboard. Both devices 
interact with the computer platform through memory-mapped buffers. Specifically, screen images can be drawn and probed by  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20121108.png)  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20121120.png)  
writing and reading, respectively, 16-bit values in a designated memory segment called screen memory map. Similarly, which key is presently pressed on the keyboard can be determined by probing a designated memory register called keyboard memory map.  
The memory maps interact with their respective I/O devices via peripheral logic that resides outside the computer. The contract is as follows: When a bit is changed in the screen’s memory map, a respective black and white pixel is drawn on the physical screen. When a key is pressed on the physical keyboard, the respective scan-code of this key appears in the keyboard’s memory map.  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20121131.png)  
We now turn to specifying the built-in chips that interface between the hardware platform and the I/O devices. This will set the stage for specifying the complete memory module that embeds these chips.  
**Screen:** The Hack computer can interact with a physical screen consisting of 256 rows of 512 black-and-white pixels each. The computer interfaces with the physical screen via a memory map, implemented by a RAM chip called Screen. This chip behaves like regular memory, meaning that it can be read and written to. In addition, it features the side effect that any bit written to it is reflected as a pixel on the physical screen (1 = black, 0 = white). The exact mapping between the memory map and the physical screen is specified in diagram 5.4  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20121154.png)    
**Keyboard:** The Hack computer can interact with a physical keyboard, like that of a personal computer. The computer interfaces with the physical keyboard via a chip called Keyboard. When a key is pressed on the physical keyboard, a unique 16-bit scan-code is emitted to the output of the Keyboard chip. When no key is pressed, the chip outputs 0. The character set of the Hack platform is given in Appendix C, along with the scan-code of each character.
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20121204.png)  

* Data Memory
The overall address space known as the Hack data memory is realized by a chip called Memory. This chip is essentially a package of three 16-bit storage devices: a RAM (16K registers, for regular data storage), a Screen (8K registers, acting as the screen memory map), and a Keyboard (1 register, acting as the keyboard memory map). The complete specification is given in diagram 5.6.  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20121216.png)  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20121224.png)  

* Computer
The topmost chip in the Hack hardware hierarchy is a Computer chip consisting of a CPU, an instruction memory, and a data memory. The computer can interact with a screen and a keyboard. The complete specification is given in diagram 5.7.  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20121236.png)  


## Implementation
* The Central Processing Unit  
When we set out to implement the Hack CPU, our objective is to come up with a logic gate architecture capable of (i) executing a given Hack instruction, and (ii) determining which instruction should be fetched and executed next. In order to do so, the proposed CPU implementation includes an ALU chip capable of computing arithmetic/logical functions, a set of registers, a program counter, and some additional gates designed to help decode, execute, and fetch instructions. Since all these building blocks were already built in previous chapters, the key question that we face now is how to arrange and connect them in a way that effects the desired CPU operation. One possible configuration is illustrated in diagram 5.8.   
The architecture shown in diagram 5.8 is used to perform three classical CPU tasks: decoding the current instruction, executing the current instruction, and deciding which instruction to fetch and execute next. We now turn to describe these three tasks.  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20122455.png)

* Memory  
The Hack Memory chip is essentially an amalgamation of three lower-level chips: RAM16K, Screen, and Keyboard. Yet this modularity is strictly implicit: users of the Memory chip, like Hack programmers or programmers who write compilers that generate Hack code, see a single address space, spanning from address 0 to address 24576 (0×0000 to 0×6000 in hexa).  
The implementation of the Memory chip (as shown in diagram 5.6) should realize this continuum effect. For example, if the address input of the Memory chip happens to be 16384, the chip logic should end up accessing address 0 in the Screen chip, and so on. This can be done using similar techniques to those used in chapter 3 to integrate small RAM units into larger ones.  
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fzhuanlan.zhihu.com%2Fp%2F343850636&psig=AOvVaw0Gf_sZKF2M2OL3SsmBH3yO&ust=1642134476450000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCMCKveXxrfUCFQAAAAAdAAAAABAD)
* Computer  
We have reached the end of our hardware journey. The topmost Computer chip can be realized using three previously built chip-parts: a CPU, a data Memory, and an instruction memory named ROM32K. Diagram 5.9 gives the details.  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20122711.png)  


[CPU {HDL}](https://github.com/feliciachou/co110a/wiki/week8.md#cpu)
[Memory {HDL}](https://github.com/feliciachou/co110a/wiki/week9.md#memory)
[COMPUTER {HDL}](https://github.com/feliciachou/co110a/wiki/week9.md#computer)  


Source Data :  
[ComputerArchitechture](https://b1391bd6-da3d-477d-8c01-38cdf774495a.filesusr.com/ugd/44046b_b2cad2eea33847869b86c541683551a7.pdf)