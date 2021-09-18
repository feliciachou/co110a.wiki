# NOT Gate 
```
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);
}
```
![](https://github.com/feliciachou/co110a/blob/master/pictures/NOT%20Gate.png)
# AND Gate 
```
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=a, b=b, out=ab);
    Not(in=ab, out=out);
}
```
![](https://github.com/feliciachou/co110a/blob/master/pictures/AND%20gate.png)
# OR Gate 
```
CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=a, out=na);
    Not(in=b, out=nb);
    Nand(a=na, b=nb, out=out);
    
}
```
![](https://github.com/feliciachou/co110a/blob/master/pictures/OR%20Gate.png)
# XOR Gate 
```
CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Or(a=a, b=b, out=oab);
    Nand(a=a, b=b, out=nab);
    And(a=oab, b=nab, out=out);
}
```
![](https://github.com/feliciachou/co110a/blob/master/pictures/XOR%20Gate.png)
# MUX Gate 
```
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=sel, out=nsel);
    And(a=a, b=n.sel, out=sel1);
    And(a=b, b=sel, out=sel2);
    Or(a=sel1, b=sel2, out=out);
}
```
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fnand2tetris-hdl.github.io%2F&psig=AOvVaw3SJ_v-m6AmOxeB1C0hbpIC&ust=1632024021049000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCMCWt7TRh_MCFQAAAAAdAAAAABAk)
# DMUX Gate 
```
CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    Not(in=sel, out=nsel);
    And(a=in, b=nsel, out=a);
    And(a=in, b=sel, out=b);
}
```
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fnand2tetris-hdl.github.io%2F&psig=AOvVaw3SJ_v-m6AmOxeB1C0hbpIC&ust=1632024021049000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCMCWt7TRh_MCFQAAAAAdAAAAABAo)
