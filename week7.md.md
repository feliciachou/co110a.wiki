#FILL
```
        @8192 //total repeat for changing the screen (n)
	D=A
	@0
	M=D //put n in RAM[0]
	@24576
	D=M
	@18
	D;JNE //if detect keyboard input, jump to line * 18
	@0 //else, start loop for white screen
	D=M //current n
	M=M-1 //next n value = current n - 1
	@0
	D;JEQ //if n equal to zero, break the loop
	@16383
	A=D+A // go to RAM[16383 + n]
	M=0 //set RAM[16383 + n] value into 0 (white screen)
	@8
	0;JMP //repeat the loop
	@0 //(line * 18) start loop for black screen
	D=M
	M=M-1
	@0
	D;JEQ
	@24576
	A=A-D // go to RAM[24576 - n]
	M=-1 //set RAM[24576 - n] value into -1 (black screen)
	@18
	0;JMP //repeat the loop
```

![](https://github.com/feliciachou/co110a/blob/master/pictures/Screenshot%202021-12-30%20211620.png)
