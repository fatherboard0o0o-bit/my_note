```cpp
---------------------------------------------------شی
گرایی-------------------------------------------------


function golam() {
    this.model = "mahdi",
    this.year = 1385
}


var mamad = new golam();

console.log(mamad.model);
console.log(mamad.year); 
====> out = peraid   1385
//به خاطر دیس در فانکشن وقتی از فانکشن نمونه برداری میشه مدل و سال هیچ تغییری نمیکنه 

---------------------------------------------------prototypes-------------------------


function golam() {                            //constractor
    this.model = "mahdi",
    this.year = 1385
}

golam.prototype.sayhello = function(){       //اضافه کردن پروتو تایپ باعص میشه که متدی به کانسترکتور اضافه کنه 
    console.log ("hello");
}

var mamad = new golam();

console.log(mamad.model);
console.log(mamad.year);

mamad.sayhello()

====> out = mahdi  1385  hello

----------------------------------------------------Array2-----------------------



var x = new Array(1,2,3,4,5,6,7);
console.log(x);
 //ساخت ارایه با متد 

 ===> out = [
  1, 2, 3, 4,
  5, 6, 7
]

---------------------------------------------------obj with prototype -----------------

function golam() {                            //constractor
    this.model = "mahdi",
    this.year = 1385
}

golam.prototype.sayhello = function(){       //اضافه کردن پروتو تایپ باعص میشه که متدی به کانسترکتور اضافه کنه 
    console.log ("hello");
}

var car = Object.create(null); //without any prototupe

var car1 = Object.create(golam);// whith golam prototype

console.log(car1.prototype);

******************************************************************************