```cpp
var x = new Map();

x.set ('name','mahdi');
//set the key and value for the map

x.set ('year',{move : "A2"});
x.set ('food',function time (){
    console.log ("ice cream");
});

for (let [key,value] of x){
    console.log (`${key} : ${value}`);
}

===> out  = name : mahdi
year : [object Object]
food : function time (){
    console.log ("ice cream");
}

---------------------------------------------

