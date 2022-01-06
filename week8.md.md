#CPU

```
    Not(in=instruction[15],out=AIns);
    Not(in=AIns,out=CIns);

    And(a=CIns, b=instruction[5], out=ALUtoA);
    Mux16(a=instruction, b=ALUout, sel=ALUtoA, out=Aregin);

    Or(a=AIns, b=ALUtoA , out=loadA);
    ARegister(in=Aregin, load=loadA , out=Aout);
    Mux16(a=Aout, b=inM , sel=instruction[12],out=AMout);

    And(a=CIns,b=instruction[4],out=loadD);
    DRegister(in=ALUout,load=loadD,out=Dout);

    ALU(x=Dout,y=AMout,zx=instruction[11],nx=instruction[10],zy=instruction[9],ny=instruction[8],f=instruction[7],no=instruction[6],
    out=ALUout,zr=ZRout,ng=NGout);

    Or16(a=false, b=Aout,out[0..14]=addressM);
    Or16(a=false, b=ALUout,out=outM);
    And(a=CIns,b=instruction[3],out=writeM);

    And(a=ZRout,b=instruction[1],out=jeq);
    And(a=NGout,b=instruction[2],out=jlt);
    Or(a=ZRout,b=NGout,out=zon);
    Not(in=zon,out=positive);
    And(a=positive,b=instruction[0],out=jgt);
    Or(a=jeq,b=jlt,out=jle);
    Or(a=jle,b=jgt,out=jumptoA);
    And(a=CIns,b=jumptoA,out=PCload);
    Not(in=PCload,out=PCinc);
    PC(in=Aout,inc=PCinc,load=PCload,reset=reset,out[0..14]=pc);
```
![](https://media.cheggcdn.com/media%2F224%2F224154c9-45b7-4a5f-bad4-e16a38b39228%2FphptGO6GE.png)

source code as reference:
[CPU](https://youtu.be/qqPlV6bbUBM)