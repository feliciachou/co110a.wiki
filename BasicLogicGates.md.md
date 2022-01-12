# Nand Gates as Not Gate 
#### NOT
The single-input Not gate, also known as ‘‘converter,’’ converts its input from0 to 1 and vice versa. The gate API is as follows:

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20015442.png)

A NOT produces complement of the input. It can have only one input, tie the inputs of a NAND gate together. Now it will work as a NOT gate. Its output is :  
Y = (A.A)’  
Y = (A)’

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20015551.png)
![](https://blogger.googleusercontent.com/img/a/AVvXsEiQ-7M4x6Nvm1cczkltqIOjel9ozMHTq6ztuPQwbC-nV0p1BG3N_5nfVDRNLZvF3aRE_JHFbwo1gfscCQN6Lhj1sqRgxn9kkRK4oCV1iX2zG_elQDcQMCjNXkgTnAzMC6XZV0oCZfrbl1nVqrjJpW31hrFyX99-mpk7YLxpQItiDHNH315d9gvDcKqD=s381)

[NOTGate{HDL}](https://github.com/feliciachou/co110a/wiki/week1.md#not-gate)

# Nand Gates as And Gate 
#### AND 

The And function returns 1 when both its inputs are 1, and 0 otherwise. The gate API is as follows:

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20020038.png)

A NAND produces complement of AND gate. So, if the output of a NAND gate is inverted, overall output will be that of an AND gate. Its output is :  
Y = ((A.B)’)’  
Y = (A.B)

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20020053.png)
![](https://blogger.googleusercontent.com/img/a/AVvXsEhoKURi479VCzSPbdvsHpDUS-FUvlJgSG0__dNgU_cosBTVer314bpNUTQtQSnnTO6fh4s8YujIxqKppr8uE6QBj5iITaUiBWghMsff5qSQw2EmP15o7jQOpvR3uEFRmK85VPq4XfaCMGGpSz6zmJeyCy6ypQEQUgstRizdJAy_K2SDLdYt2q69H2Dm=s580)

[ANDGate{HDL}](https://github.com/feliciachou/co110a/wiki/week1.md#and-gate)

# Nand Gates as Or Gate 
#### OR 

The Or function returns 1 when at least one of its inputs is 1, and 0 otherwise. The gate API is as follows:

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20021751.png)

# Multiplexor
#### MUX
A multiplexor (figure 1.8) is a three-input gate that uses one of the inputs, called ‘‘selection bit,’’ to select and output one of the other two inputs, called ‘‘data bits.’’ Thus, a better name for this device might have been selector. The name multiplexor was adopted from communications systems, where similar devices are used to serialize (multiplex) several input signals over a single output wire.  

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20023446.png)
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20023506.png)
![](https://nand2tetris-hdl.github.io/img/mux.png)  
[MUXGate](https://github.com/feliciachou/co110a/wiki/week1.md#mux-gate)
[MUX](https://nand2tetris-hdl.github.io/#mux)  

# Demultiplexor
#### DMUX
A demultiplexor (figure 1.9) performs the opposite function of a multiplexor: It takes a single input and channels it to one of two possible outputs according to a selector bit that specifies which output to chose.

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20023517.png)  
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20023531.png)  
![](https://nand2tetris-hdl.github.io/img/dmux.png)  
[DMUXGate](https://github.com/feliciachou/co110a/wiki/week1.md#dmux-gate)
[DMUX](https://nand2tetris-hdl.github.io/#dmux)  

From DeMorgan’s theorems:  
(A.B)’ = A’ + B’  
(A’.B’)’ = A’’ + B’’ = A + B  
So, give the inverted inputs to a NAND gate, obtain OR operation at output.  

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20021811.png)
![](https://blogger.googleusercontent.com/img/a/AVvXsEjtO2N-8ylsAQzHYr3sfYUcJ9fUdKcNf8Jj33KqyKYD40t9akpbT5l-ZnJ5FQATByuk7Od0QlbPC3ykILXfpSX9JT0q3eakBNcjMYLmzRAs95c20QQyRwUcQqys4t4ebBzFpAdk39r_X4bkCDUtMdmc0TccrrEeuTDpH1WExFLE1mGxsiqYLC7zRAiQ=s639)

[ORGate{HDL}](https://github.com/feliciachou/co110a/wiki/week1.md#or-gate)

# Nand Gates as Xor Gate 
#### XOR 

The Xor function, also known as ‘‘exclusive or,’’ returns 1 when its two inputs have opposing values, and 0 otherwise. The gate API is as follows:

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20021828.png)

The output of a two input Ex-OR gate is shown by: Y = A’B + AB’. This can be achieved with the logic diagram shown in the left side. 
   
![](http://vlabs.iitb.ac.in/vlabs-dev/labs/digital-electronics/experiments/realization-of-logic-functions-iitr/images/gate/ex1.PNG)
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20021854.png)

[XORGate{HDL}](https://github.com/feliciachou/co110a/wiki/week1.md#xor-gate)

Source Code :  
[BasicLogicGatesAPI's](https://b1391bd6-da3d-477d-8c01-38cdf774495a.filesusr.com/ugd/44046b_f2c9e41f0b204a34ab78be0ae4953128.pdf)
[NandtoBasicLogicGates](http://vlabs.iitb.ac.in/vlabs-dev/labs/digital-electronics/experiments/realization-of-logic-functions-iitr/theory.html)
