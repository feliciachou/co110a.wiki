# ALU
```
CHIP ALU {
    IN  
        x[16], y[16],  // 16-bit inputs        
        zx, // zero the x input?
        nx, // negate the x input?
        zy, // zero the y input?
        ny, // negate the y input?
        f,  // compute out = x + y (if 1) or x & y (if 0)
        no; // negate the out output?

    OUT 
        out[16], // 16-bit output
        zr, // 1 if (out == 0), 0 otherwise
        ng; // 1 if (out < 0),  0 otherwise

    PARTS:
   // Put you code here:
    Mux16(a=x, b=false, sel=zx, out=zxout);//zx

    Not16(in=zxout, out=notzx);//nx
    Mux16(a=zxout, b=notzx,sel=nx,out=nxout); 

    Mux16(a=y,b=false,sel=zy,out=zyout);//zy

    Not16(in=zyout,out=notzy);//ny
    Mux16(a=zyout,b=notzy,sel=ny,out=nyout); 

    //f
    And16(a=nxout, b=nyout, out=andout);
    Add16(a=nxout, b=nyout, out=addout);
    Mux16(a=andout,b=addout,sel=f,out=fout);

    Not16(in=fout,out=notfout);//no
    Mux16(a=fout, b=notfout, sel=no, out=out, out[0..7]=zr1out, out[8..15]=zr2out, out[15]=ng);

    Or8Way(in=zr1out, out=or1out);
    Or8Way(in=zr2out, out=or2out);
    Or(a=or1out, b=or2out, out=or3out);
    Not(in=or3out, out=zr);
}
```
![](https://github.com/feliciachou/co110a/blob/master/pictures/84782.jpg)