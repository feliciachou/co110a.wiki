# RAM64
```
CHIP RAM64 {
    IN in[16], load, address[6];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load, sel=address[0..2], a=aload,b=bload,c=cload,d=dload,e=eload,f=fload,g=gload,h=hload);

    RAM8(in=in, load=aload, address=address[3..5], out=aout);
    RAM8(in=in, load=bload, address=address[3..5], out=bout);
    RAM8(in=in, load=cload, address=address[3..5], out=cout);
    RAM8(in=in, load=dload, address=address[3..5], out=dout);
    RAM8(in=in, load=eload, address=address[3..5], out=eout);
    RAM8(in=in, load=fload, address=address[3..5], out=fout);
    RAM8(in=in, load=gload, address=address[3..5], out=gout);
    RAM8(in=in, load=hload, address=address[3..5], out=hout);
    
    Mux8Way16(a=aout, b=bout, c=cout, d=dout, e=eout, f=fout, g=gout, h=hout, sel=address[0..2], out=out);
}
```

# RAM512
```
CHIP RAM512 {
    IN in[16], load, address[9];
    OUT out[16];

    PARTS:
    // Put your code here:

    DMux8Way(in=load, sel=address[0..2], a=aload,b=bload,c=cload,d=dload,e=eload,f=fload,g=gload,h=hload);

    RAM64(in=in, load=aload, address=address[3..8], out=aout);
    RAM64(in=in, load=bload, address=address[3..8], out=bout);
    RAM64(in=in, load=cload, address=address[3..8], out=cout);
    RAM64(in=in, load=dload, address=address[3..8], out=dout);
    RAM64(in=in, load=eload, address=address[3..8], out=eout);
    RAM64(in=in, load=fload, address=address[3..8], out=fout);
    RAM64(in=in, load=gload, address=address[3..8], out=gout);
    RAM64(in=in, load=hload, address=address[3..8], out=hout);
    
    Mux8Way16(a=aout, b=bout, c=cout, d=dout, e=eout, f=fout, g=gout, h=hout, sel=address[0..2], out=out);

}
```

# RAM4K
```
CHIP RAM4K {
    IN in[16], load, address[12];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load, sel=address[0..2], a=aload,b=bload,c=cload,d=dload,e=eload,f=fload,g=gload,h=hload);
    RAM512(in=in, load=aload, address=address[3..11], out=aout);
    RAM512(in=in, load=bload, address=address[3..11], out=bout);
    RAM512(in=in, load=cload, address=address[3..11], out=cout);
    RAM512(in=in, load=dload, address=address[3..11], out=dout);
    RAM512(in=in, load=eload, address=address[3..11], out=eout);
    RAM512(in=in, load=fload, address=address[3..11], out=fout);
    RAM512(in=in, load=gload, address=address[3..11], out=gout);
    RAM512(in=in, load=hload, address=address[3..11], out=hout);
    Mux8Way16(a=aout, b=bout, c=cout, d=dout, e=eout, f=fout, g=gout, h=hout, sel=address[0..2], out=out);
}
```

# RAM16K
```
CHIP RAM16K {
    IN in[16], load, address[14];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux4Way(in=load, sel=address[0..1], a=aload,b=bload,c=cload,d=dload);
    RAM4K(in=in, load=aload, address=address[2..13], out=aout);
    RAM4K(in=in, load=bload, address=address[2..13], out=bout);
    RAM4K(in=in, load=cload, address=address[2..13], out=cout);
    RAM4K(in=in, load=dload, address=address[2..13], out=dout);
    Mux4Way16(a=aout, b=bout, c=cout, d=dout, sel=address[0..1], out=out);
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
    Register(in=ifInc, load=true, out=o, out=out);
    Inc16(in=o, out=oInc);
    
    Mux16(a=ifReset, b=in,    sel=load,  out=ifLoad);
    Mux16(a=ifLoad, b=false,  sel=reset, out=ifInc);
    Mux16(a=o,   b=oInc,  sel=inc,   out=ifReset);
}
```
![](https://nand2tetris-hdl.github.io/img/pc.png)