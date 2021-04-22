# 第八周 JS
## If
```Var score =59
if(score>=60)
console.log("及格");
else
console.log("不及格")
終端輸入:
deno run if.js
```
## For
```for (var i=1;i<=10;i++)
{
    console.log("i=",1);
}
終端輸入:
deno run for.js
```
## forbrack
```for (var i=1;i<=10;i++)
{
    if(i==3) continue;
    if(i==8) break;
    console.log("i=",1);
}
終端輸入:
deno run forbrack.js
```
## forof
```var a =[1,6,2,5,3,6,1];

 
    
for (var o of a)
{
    console.log("o=%s",o);
}
終端輸入:
deno run forof.js
```
## foreach
```var a =[1,6,2,5,3,6,1];

for (var i in a)
{
    console.log("a[%s]=%d",i,a[i]);
}
終端輸入:
deno run foreach.js

