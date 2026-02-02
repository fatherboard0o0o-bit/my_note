```cpp

----------------------------charat -------------

var mystring = "Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus."

var x =mystring.charAt (0);
console.log (x)

===> out = L

----------------------------touppercase & tolowercase -------------------

var mystring = "Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus."

var x =mystring.toUpperCase ();
console.log (x)

===> out = LOREM IPSUM DOLOR SIT AMET CONSECTETUR ADIPISCING ELIT QUISQUE FAUCIBUS.

_____________________________________

var mystring = "Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus."

var x =mystring.toLowerCase ();
console.log (x)

===> out = lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.

---------------------------------split----------------

var mystring = "Lorem ipsum  * dolor sit * amet consectetur adipiscing *  elit quisque faucibus."

var x =mystring.split ("*");
console.log (x)

===>out = [
  'Lorem',      'ipsum',
  'dolor',      'sit',
  'amet',       'consectetur',
  'adipiscing', 'elit',
  'quisque',    'faucibus.'
]
------------------------------------trim-------------

var mystring = "                          Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus."

var x =mystring.trim;
console.log (x)

===> out = Lorem ipsum  * dolor sit * amet consectetur adipiscing *  elit quisque faucibus.

-----------------------------------indexof -----------

// دقیقیا مثل لیست


-----------------------------------substr ------------

var mystring = "Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus."

var x =mystring.substr (1,10);

console.log (x);

===>out = orem ipsum

------------------------------------replace----------

var mystring = "Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus."

var x =mystring.replace ("Lorem","internetFan");

console.log (x);

===> out = internetFan ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.

--------------------------startwith--------------------

var mystring = "Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus."

var x =mystring.startsWith("Lorem");

console.log (x);

===> out = true
-----------------------------endwith-------------------

var mystring = "Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus."

var x =mystring.endsWith("mahdi.");

console.log (x);

===>out =  false
------------------------------------repear-------------------

var mystring = "Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus."

var x =mystring.repeat(10);

console.log (x);

===> out = Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.Lorem ipsum dolor sit amet consectetur adipiscing elit quisque faucibus.


-----------------------=-------------------

//حتا میتونیم از این متد ها به صورت ترکیبی استفاده کنیم مثل =>

"mahdi".charat(0).touppercase();

===>out = Mahdi



************************************************************************