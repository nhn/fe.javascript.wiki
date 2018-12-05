## IE에서 Object.keys 사용 시 오류가 발생해요
Object.keys는 객체의 열거 가능한 속성 및 메서드의 이름을 반환하는 API이다.<br>
IE9 이상에서만 지원되기 때문에, 저버전 브라우저에서는 for-in 구문을 이용해야 한다.<br>


```
발생환경        IE6, IE7, IE8
```


> Solution:<br>
IE6~8에서는 Object.keys 대신 for-in 구문을 사용한다.

<br>


[As-Is]


```javascript
// Create a constructor function.
function Pasta(grain, width, shape) {
    this.grain = grain;
    this.width = width;
    this.shape = shape;

    // Define a method.
    this.toString = function () {
        return (this.grain + ", " + this.width + ", " + this.shape);
    }

    ...
}

// Create an object.
var spaghetti = new Pasta("wheat", 0.2, "circle");

// Put the enumerable properties and methods of the object in an array.
var arr = Object.keys(spaghetti);
...
```

<br>


[To-Be]


```javascript
// Create a constructor function.
function Pasta(grain, width, shape) {
    ...
}

// Create an object.
var spaghetti = new Pasta("wheat", 0.2, "circle");

// Put the enumerable properties and methods of the object in an array.
var arr = [];
for(var key in spaghetti) {
    arr.push(key);
}
...
```