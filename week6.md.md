# RAM64
```
CHIP RAM64 {
    IN in[16], load, address[6];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load, sel=address[3..5], a=a, b=b, c=c, d=d, e=e, f=f, g=g, h=h);
    RAM8(in=in, load=a, address=address[0..2], out=ra);
    RAM8(in=in, load=b, address=address[0..2], out=rb);
    RAM8(in=in, load=c, address=address[0..2], out=rc);
    RAM8(in=in, load=d, address=address[0..2], out=rd);
    RAM8(in=in, load=e, address=address[0..2], out=re);
    RAM8(in=in, load=f, address=address[0..2], out=rf);
    RAM8(in=in, load=g, address=address[0..2], out=rg);
    RAM8(in=in, load=h, address=address[0..2], out=rh);
    Mux8Way16(a=ra, b=rb, c=rc, d=rd, e=re, f=rf, g=rg, h=rh, sel=address[3..5], out=out);
}
```

# RAM512
```
CHIP RAM512 {
    IN in[16], load, address[9];
    OUT out[16];

    PARTS:
    // Put your code here:

    DMux8Way(in=load, sel=address[6..8], a=a, b=b, c=c, d=d, e=e, f=f, g=g, h=h);
    RAM64(in=in, load=a, address=address[0..5], out=ra);
    RAM64(in=in, load=b, address=address[0..5], out=rb);
    RAM64(in=in, load=c, address=address[0..5], out=rc);
    RAM64(in=in, load=d, address=address[0..5], out=rd);
    RAM64(in=in, load=e, address=address[0..5], out=re);
    RAM64(in=in, load=f, address=address[0..5], out=Rrf);
    RAM64(in=in, load=g, address=address[0..5], out=rg);
    RAM64(in=in, load=h, address=address[0..5], out=rh);
    Mux8Way16(a=ra, b=rb, c=rc, d=rd, e=re, f=rf, g=rg, h=rh, sel=address[6..8], out=out);

}
```

# RAM4K
```
CHIP RAM4K {
    IN in[16], load, address[12];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load, sel=address[9..11], a=a, b=b, c=c, d=d, e=e, f=f, g=g, h=h);
    RAM512(in=in, load=a, address=address[0..8], out=ra);
    RAM512(in=in, load=b, address=address[0..8], out=rb);
    RAM512(in=in, load=c, address=address[0..8], out=rc);
    RAM512(in=in, load=d, address=address[0..8], out=rd);
    RAM512(in=in, load=e, address=address[0..8], out=re);
    RAM512(in=in, load=f, address=address[0..8], out=rf);
    RAM512(in=in, load=g, address=address[0..8], out=rg);
    RAM512(in=in, load=h, address=address[0..8], out=rh);
    Mux8Way16(a=ra, b=rb, c=rc, d=rd, e=re, f=rf, g=rg, h=rh, sel=address[9..11], out=out);
}
```

# RAM16K
```
CHIP RAM16K {
    IN in[16], load, address[14];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux4Way(in=load, sel=address[12..13], a=a, b=b, c=c, d=d);
    RAM4K(in=in, load=a, address=address[0..11], out=ra);
    RAM4K(in=in, load=b, address=address[0..11], out=rb);
    RAM4K(in=in, load=c, address=address[0..11], out=rc);
    RAM4K(in=in, load=d, address=address[0..11], out=rd);
    Mux4Way16(a=ra, b=rb, c=rc, d=rd, sel=address[12..13], out=out);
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

source code as reference:
[RAM](https://github.com/NubletZ/co109a/tree/master/HW/6)
[PC](https://people.duke.edu/~nts9/logicgates/PC.hdl)