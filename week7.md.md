#FILL
```
        @8192 
	D=A
	@0
	M=D 
	@24576
	D=M
	@18
	D;JNE 
	@0 
	D=M 
	M=M-1 
	@0
	D;JEQ 
	@16383
	A=D+A
	M=0 
	@8
	0;JMP 
	@0 
	D=M
	M=M-1
	@0
	D;JEQ
	@24576
	A=A-D 
	M=-1 
	@18
	0;JMP 
```
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202021-12-30%20211635.png)
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202021-12-30%20211620.png)


#MULT
```
@2
M=0	

@0
D=M
@END
D;JEQ	

@1
D=M
@END
D;JEQ	

@0	
D=M	
@3	
M=D	


(LOOP)
@1	
D=M	

@2	
M=D+M	

@3	
M=M-1	

D=M	
@LOOP	
D;JGT	


(END)
@END
0;JMP	

```
![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202021-12-30%20213316.png)


reference code for :
[fill](https://github.com/NubletZ/co109a/blob/master/HW/9/Fill.asm) 
[mult](https://people.duke.edu/~nts9/asmtoml/Mult.asm)