```cpp
‍‍

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>

    <script src="main.js">
    // java script code
    </script>
    
</body>
</html>

--------------------------------var-----------------------------------------

var -(name of variable)- = 55 (value) =>{

    example => 

   var age = 55
}

## متغییر ها ی جاوا اسکری\ت هم استرینگ عدد میکنن هم عدد و هر نوغ متغییر دیگه ای 

var hight = 2.5;

var name = "mahdi";

.
.
.

-------------------------------------type of---------------------------------------

typeof =>نوع متغییر رو به عنوان خروجی میده 

type of "-----"; (number,boolean,string ,....)

------------------------------------Array--------------------------------------------

Array =>

var myarray = [0,"mahdi",true];
               0    1     2     

console.log (myarray[2]); => output = true

-------------------------------------obj-------------------------------------------

obj =>

var mewo = {
    name:"mahdi",
    year:195
}

console.log(mewo.name);
-------------------------------------***----------------------------------------

var a = 10;

var b = "10";

console.log (a+b); => output = 1010

-----------------------------------tostring tofixed-----------------------------------------

var c = 10

c.tostring => out = "10"(string)

var d = 2.22222222222

d.tofixed(1)=> out = 2.2
d.tofixed(3)==> out = 2.222

--------------------------------------function----------------------------------------

function name() {

    //java script code
    console.log("hello world");

}

name();==> out = "hello world";

__

function name(a,b) {
    //java script code

    console.log  (a+b);
}

name(2,9) ==> out = 11

var e = name(2,5); ==> out = nothing (برای اینکه این فانکشن قراره از دو عدد لاگ بگیره و قرار نیس خروجیی رو برگردون)

__

function name(a,b) {
    //java script code
    return a+b;
}

var f = name(2,9);
console.log (f);==> out = 11

-----------------------------------if else----------------------------------

if (شرط) {
    // js code
} else {
    // js code
}

__

var num = "hesamm";

if (num.length > 5){
    console.log ("bigger than five");
}

----------------------------------------switch-------------------------

switch (10) {
    case 1:
        console.log ("numer is 1");
        break;
    case 4:
        console.log ("number is 4")
        break;

    default:
        console.log ("number is not existed")
        break;
}

---------------------------------------------obj2---------------------------

var car = {
    model:"peraid",
    year : 1395,
    sayhello : function (){
        return this.model+" dar sale "+this.year+" sakhte shode ast";
    },
    detail :{
        color:["red","blue","green"],
        wheels : 4
    }
}

--------------------------------------------obj3-----------------------------------

var car = new Object();
car.model = "peraid";
car.year = 1395;
car.sayhello= function sayhello(){
    return this.model + " "+this.year;
}

console.log(car.sayhello())

--------------------------------------do while------------------------

do {

}while(شرط)

------------------------------------for each------------------------------

var myarray = new Array(1,2,3,4);

myarray.forEach ((item , index)=>{
    console.log (item+"=> " +index  ) ;
})

===> out = 
1=> 0
2=> 1
3=> 2
4=> 3

------------------------------------------reduse-------------------------

var myarray = new Array(1,2,3,4);

var mm = myarray.reduce (function (total,valu){
    return total + valu ;
})

console.log(mm);

out => 10

****************************************************************