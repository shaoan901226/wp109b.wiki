# 第九週 JS

## array2
```var a=
[
    [1,6,2],
    [5,3,6]
];

for (vari=0;i<a.length;i++)
{
    var line = "";
    for (var j=0;j<a[i].length;j++)
 {
    line=line+a[i][j]+";"
 }
console.log(line);
}
```
## funtion
```//第一種寫法,直接宣告函數
funtion SubtleCrypto(a.b)
{
    return a-b;
}
//第二種寫法,將匿名函數指定給變數
var add = funtion(a,b)
{
    return a+b
}
console.log("add(3,5=",add(3,5),"sub(7,2)=",sub(7,2));
```
## max
```funtion max(a,b)
{
    if (a>b)
    return a;
    else
    return b;
}
var m =max(9,5);
console.log("max(9,5)="+m);
```
## modify
```funtion modify(num,array)
{
    num = num +1;
    array[0]=array[0]+1;
}

var n=3,a=[3,2,1];

modify(n,a);

console.log("n=",n,"a=",a);
```
## fptr
```funtion sub(a,b)
{
    return a-b;
}

funtion f5(f,a)
{
    return f(a,5);
}

console.log("(8,5)"=+sub(8,5));
console.log("f5(sub,8)"=+sub(sub,8));
```
## df
```funtion departFocus(f,x)
{
    var dx = 0.001;
    var dy = f(x+dx)-f(x);
    return dy/dx
}

funtion square(x)
{
    return x*x;
}

console.log('df(x^2,2)='+df(square,2));
console.log('df(x^2,2)='+df(function(x){return x*x;},
console.log('df(sin(x/4),pi/4)='+df(Math.sin,3.14159/4);
```




