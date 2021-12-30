# RAM64
```
CHIP RAM64 {
    IN in[16], load, address[6];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load, sel=address[3..5], a=la, b=lb, c=lc, d=ld, e=le, f=lf, g=lg, h=lh);
    RAM8(in=in, load=la, address=address[0..2], out=RAMa);
    RAM8(in=in, load=lb, address=address[0..2], out=RAMb);
    RAM8(in=in, load=lc, address=address[0..2], out=RAMc);
    RAM8(in=in, load=ld, address=address[0..2], out=RAMd);
    RAM8(in=in, load=le, address=address[0..2], out=RAMe);
    RAM8(in=in, load=lf, address=address[0..2], out=RAMf);
    RAM8(in=in, load=lg, address=address[0..2], out=RAMg);
    RAM8(in=in, load=lh, address=address[0..2], out=RAMh);
    Mux8Way16(a=RAMa, b=RAMb, c=RAMc, d=RAMd, e=RAMe, f=RAMf, g=RAMg, h=RAMh, sel=address[3..5], out=out);
}
}
```

# RAM512
```
CHIP RAM512 {
    IN in[16], load, address[9];
    OUT out[16];

    PARTS:
    // Put your code here:

    DMux8Way(in=load, sel=address[6..8], a=dA, b=dB, c=dC, d=dD, e=dE, f=dF, g=dG, h=dH);
    RAM64(in=in, load=dA, address=address[0..5], out=RAMa);
    RAM64(in=in, load=dB, address=address[0..5], out=RAMb);
    RAM64(in=in, load=dC, address=address[0..5], out=RAMc);
    RAM64(in=in, load=dD, address=address[0..5], out=RAMd);
    RAM64(in=in, load=dE, address=address[0..5], out=RAMe);
    RAM64(in=in, load=dF, address=address[0..5], out=RAMf);
    RAM64(in=in, load=dG, address=address[0..5], out=RAMg);
    RAM64(in=in, load=dH, address=address[0..5], out=RAMh);
    Mux8Way16(a=RAMa, b=RAMb, c=RAMc, d=RAMd, e=RAMe, f=RAMf, g=RAMg, h=RAMh, sel=address[6..8], out=out);
}
```

# RAM4K
```
CHIP RAM4K {
    IN in[16], load, address[12];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load, sel=address[9..11], a=dA, b=dB, c=dC, d=dD, e=dE, f=dF, g=dG, h=dH);
    RAM512(in=in, load=dA, address=address[0..8], out=RAMa);
    RAM512(in=in, load=dB, address=address[0..8], out=RAMb);
    RAM512(in=in, load=dC, address=address[0..8], out=RAMc);
    RAM512(in=in, load=dD, address=address[0..8], out=RAMd);
    RAM512(in=in, load=dE, address=address[0..8], out=RAMe);
    RAM512(in=in, load=dF, address=address[0..8], out=RAMf);
    RAM512(in=in, load=dG, address=address[0..8], out=RAMg);
    RAM512(in=in, load=dH, address=address[0..8], out=RAMh);
    Mux8Way16(a=RAMa, b=RAMb, c=RAMc, d=RAMd, e=RAMe, f=RAMf, g=RAMg, h=RAMh, sel=address[9..11], out=out);
}
```

# RAM16K
```
CHIP RAM16K {
    IN in[16], load, address[14];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux4Way(in=load, sel=address[12..13], a=dA, b=dB, c=dC, d=dD);
    RAM4K(in=in, load=dA, address=address[0..11], out=RAMa);
    RAM4K(in=in, load=dB, address=address[0..11], out=RAMb);
    RAM4K(in=in, load=dC, address=address[0..11], out=RAMc);
    RAM4K(in=in, load=dD, address=address[0..11], out=RAMd);
    Mux4Way16(a=RAMa, b=RAMb, c=RAMc, d=RAMd, sel=address[12..13], out=out);
}
```
![](https://nand2tetris-hdl.github.io/img/ram16k.png)
# PC
```
CHIP PC {
    IN in[16],load,inc,reset;
    OUT out[16];

    PARTS:
    // Put your code here:
    Inc16(in=oo,out=incd);
    Mux16(a=oo,b=incd,sel=inc,out=o);
    Mux16(a=o,b=in,sel=load,out=uu);
    Mux16(a=uu,b[0..15]=false,sel=reset,out=this);
    Register(in=this,load=true,out=out,out=oo);
}
```
![](https://nand2tetris-hdl.github.io/img/pc.png)

source code :
[RAM](https://github.com/NubletZ/co109a/tree/master/HW/6)
[PC](https://people.duke.edu/~nts9/logicgates/PC.hdl)