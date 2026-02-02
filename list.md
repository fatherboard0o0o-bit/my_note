```cpp
______________________________push

var mylist = [1,2,3,4,5,7,8,9];

mylist.push (6);
// اضافه کردن عضو به لیست از سمت راست 

console.log (mylist);

===> out = [
  1, 2, 3, 4, 5,
  7, 8, 9, 6
]

_______________ pop

var mylist = [1,2,3,4,5,7,8,9];

mylist.pop ();
// حذف عضو از سمت راست 

console.log (mylist);

===> out = [
  1, 2, 3, 4,
  5, 7, 8
]

ــــــــــــــــ  shift

var mylist = [1,2,3,4,5,7,8,9];

mylist.shift ();
// حذف عضو از سمت چپ

console.log (mylist);

===> out = [
  2, 3, 4, 5,
  7, 8, 9
]

_______________ unshift

var mylist = [1,2,3,4,5,7,8,9];

mylist.unshift (11);
// اضافه کردن عضو به لیست از سمت چپ

console.log (mylist);

===> out = [
  11, 1, 2, 3, 4,
   5, 7, 8, 9
]

_______________________ indexof ()

var mylist = [1,2,3,4,5,7,8,9];

var x = mylist.indexOf(5);
//میگه که عضو مورد نظر کجای لیست قرار داره 

console.log (x);

===> out = 4

____________________________ slice

var mylist = [1,2,3,4,5,7,8,9];

var x = mylist.slice (3,6);
// slice the list

console.log (x);

===> out = [ 4 , 5 , 7 ]

_________________________ join

var mylist = [1,2,3,4,5,7,8,9];

var x = mylist.join ("-_<*>_-");
// کل ایتم ها استرینگ میکنه و بینشون علامت داخل ارگیومنتشو میزاره 

console.log (x);

===> out = 1-_<*>_-2-_<*>_-3-_<*>_-4-_<*>_-5-_<*>_-7-_<*>_-8-_<*>_-9

________________________concat

var mylist = [1,2,3,4,5,7,8,9];
var mylist2 = [10,11,12,13]

var conect = mylist.concat (mylist2);
//دو تا استرینگ یا دو تا لیست رو بهم میچسبونه 

console.log (conect);

===> out = [
   1,  2, 3,  4,  5,
   7,  8, 9, 10, 11,
  12, 13
]
 
ــــــــــــــــــــــــsort

________________________reverse

var mylist = [1,2,3,4,5,7,8,9];

var x  = mylist.reverse()

console.log (x);

===> out = [
  9, 8, 7, 5,
  4, 3, 2, 1
]
_________________________splice

var mylist = [1,2,3,4,5,7,8,9];

var x  = mylist.splice (2,4)
//از ایندکس ۲ تا ۳ تا ی یعدش رو نماشی میشه (جمعن میشه ۴ عدد)

console.log (x);

===> out = [ 3, 4, 5, 7 ]



________________________filter

var mylist = [1,2,3,4,5,7,8,9];

var x  = mylist.filter (function (item){
    return item % 2 == 0 
})
// filter the list

console.log (x);

===> out = [ 2, 4, 8 ]

_________________________map

var mylist = [1,2,3,4,5,7,8,9];

var x  = mylist.map (function(item){
    return item * 2;
})
// change the item of list

console.log (x);

****************************************************************