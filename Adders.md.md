Hierarchy of three adders, leading to a multi-bit adder chip:
* Half-adder: designed to add two bits
* Full-adder: designed to add three bits
* Adder : designed to add two n-bit numbers
* A special-purpose adder, called Incrementer, designed to add 1 to agiven number.

# Half-Adder
#### HA
The first step on our way to adding binary numbers is to be able to add two bits. Let us call the least significant bit of the addition sum, and the most significant bit carry. Figure 2.2 presents a chip, called half-adder, designed to carry out this operation.  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20051351.png)  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20051405.png)  
![](https://projects-static.raspberrypi.org/projects/halfadder/fbd927fdbca5dcb6631fad44fa49ec03feafd80c/en/images/fig1.png)  
[Half-Adder{HDL}](https://github.com/feliciachou/co110a/wiki/week3.md#half-adder)


# Full-Adder
#### FA
Now that we know how to add two bits, figure 2.3 presents a full-adder chip, designed to add three bits. Like the half-adder case, the full-adder chip produces two outputs: the least significant bit of the addition, and the carry bit.  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20051414.png)  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20051430.png)  
![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a9/Full-adder.svg/550px-Full-adder.svg.png)  
![](https://static.javatpoint.com/tutorial/digital-electronics/images/full-adder2.png)  
[Full-Adder{HDL}](https://github.com/feliciachou/co110a/wiki/week3.md#full-adder)

# Adder
#### Add16
Memory and register chips represent integer numbers by n-bit patterns, n being 16, 32, 64, and so forth—depending on the computer platform. The chip whose job is to add such numbers is called a multi-bit adder, or simply adder. Figure 2.4 presents a 16-bit adder, noting that the same logic and specifications scale up as is to any n-bit adder.  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20051452.png)  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20051502.png)
![](https://zhangruochi.com/Boolean-Arithmetic/2019/05/21/Multibitadder.png)   
[Add16{HDL}](https://github.com/feliciachou/co110a/wiki/week3.md#add16)

# Incrementer
#### Inc16
It is convenient to have a special-purpose chip dedicated to adding the constant 1 to a given number. Here is the specification of a 16-bit incrementer:  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20051516.png)

![](https://tomorrow0w0.gitbooks.io/nand2tetris-homework/content/assets/inc16.jpg) 
[Inc16{HDL}](https://github.com/feliciachou/co110a/wiki/week3.md#inc16)

Source Code :  
[Adders&ALU](https://b1391bd6-da3d-477d-8c01-38cdf774495a.filesusr.com/ugd/44046b_f0eaab042ba042dcb58f3e08b46bb4d7.pdf)
[HDL API & Gate Design Reference](https://nand2tetris-hdl.github.io/)
