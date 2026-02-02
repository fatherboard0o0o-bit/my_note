```cpp

-------------------------------apply -----------

var book = {
    name:"jungle book",
    chap: 3
}
javeif.apply(book);
function javeif () {
    console.log (this.name);
}

javeif()

==> out = jungle book

------------------------------------------------

var book = {
    name:"jungle book",
    chap: 3
}
javeif.apply(book);
function javeif () {
    return 'name : '+ this.name + ' chap : ' + this.chap ;
}

console.log(javeif.apply(book));

//apply
//همیشه مقدار ریترن رو برمیگردونه 

*****************************************************************************