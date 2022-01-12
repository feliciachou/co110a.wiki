# Nand Gates as NOt Gate 
#### NOT
The single-input Not gate, also known as ‘‘converter,’’ converts its input from0 to 1 and vice versa. The gate API is as follows:

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20015442.png)

A NOT produces complement of the input. It can have only one input, tie the inputs of a NAND gate together. Now it will work as a NOT gate. Its output is :
Y = (A.A)’
Y = (A)’

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20015551.png)
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.learnelectronicswithme.com%2F2021%2F10%2Fnandnor-implementations-implementing.html&psig=AOvVaw0CsCVbN1gHmlKiwNnof1TJ&ust=1642095851303000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCJiKgPPhrPUCFQAAAAAdAAAAABAP)
[NOTGate{HDL}](https://github.com/feliciachou/co110a/wiki/week1.md#not-gate)

# Nand Gates as And Gate 
#### AND 

The And function returns 1 when both its inputs are 1, and 0 otherwise. The gate API is as follows:

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20020038.png)

A NAND produces complement of AND gate. So, if the output of a NAND gate is inverted, overall output will be that of an AND gate.

Y = ((A.B)’)’
Y = (A.B)

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202022-01-13%20020053.png)
![](https://blogger.googleusercontent.com/img/a/AVvXsEhoKURi479VCzSPbdvsHpDUS-FUvlJgSG0__dNgU_cosBTVer314bpNUTQtQSnnTO6fh4s8YujIxqKppr8uE6QBj5iITaUiBWghMsff5qSQw2EmP15o7jQOpvR3uEFRmK85VPq4XfaCMGGpSz6zmJeyCy6ypQEQUgstRizdJAy_K2SDLdYt2q69H2Dm=s580)
[ANDGate{HDL}](https://github.com/feliciachou/co110a/wiki/week1.md#and-gate)
