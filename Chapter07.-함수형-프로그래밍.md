
---

## 7.3 자바스크립트에서의 함수형 프로그래밍을 활용한 주요함수
### 7.3.1 함수 적용
- 함수적용`Applying function` 함수형 프로그래밍에서 사용되는 용어
- 함수
	- 입력을 넣고 출력을 받는 기능
	- 인자 혹은 반환 값으로 전달된 *함수를 특정 데이터에 적용시키는 개념*
- 함수를 호출하는 역할을 하는 메서드 `apply`
> func함수를 Obj 객체와 Args인자 배열에 적용시킨다

```
func.apply(Obj, Args)
```

---

### 7.3.2 커링

- 커링: 특정 함수에 정의된 인자의 일부를 넣어 고정시키고, 나머지를 인자로 받는 새로운 함수를 만드는 것

```javascript
function calculate(a, b, c) {
    return a*b+c;
}

function curry(func) {
    // 첫번째 인자(함수명)를 제외한 나머지 Array로 반환
    var args = Array.prototype.slice.call(arguments, 1);

    return function () {
        return func.apply(null, args.concat(Array.prototype.slice.call(arguments)));
    };
}

var new_func1 = curry(calculate, 1);
console.log(new_func1(2, 3));   // 5 <= (1)*2+3
var new_func2 = curry(calculate, 1, 3);
console.log(new_func2(3));      // 6 <= (1*3)+3
```

---

### 7.3.3 bind
- `bind()`함수: 커링 기법을 활용한 함수
- 사용자가 고정시키고자 하는 인자를 `bind()` 함수를 호출할 때 인자로 넘겨주고 반환받은 함수를 호출하면서 나머지 가변 인자를 넣어줄 수 있음
- `curry()`함수와 다른점은 함수를 호출할 때 `this`에 바인딩시킬 객체를 사용자가 넣어줄 수 있다는 점 (첫번째 인자)

```javascript
var print_all = function (arg) {
    for(var i in this) console.log(i + " : " + this[i]);
    for(var i in arguments) console.log(i + " : " + arguments[i]);
};

var myobj = {name : "zzoon"};
var myfunc = print_all.bind(myobj);
myfunc();   // name : zzoon

var myfunc1 = print_all.bind(myobj, "tony", "others");
myfunc1("kenny");   // name : zzoon , 0 : tony , 1 : others , 2 : kenny
```

---

### 7.3.4 래퍼 (1/2)

- 래퍼`wrapper`: 특정 함수를 자신의 함수로 덮어쓰는 것
- 원래 함수 기능을 잃어버리지 않은 상태로 자신의 로직을 수행할 수 있어야 함
- 다형성`polymorphism`의 특성을 살리기 위한 오버라이드`override`
- 기존에 제공되는 함수에서 사용자가 원하는 로직을 추가하고 싶다거나, 기존에 있는 버그를 피해가고자 할때 많이 사용

```javascript
function wrap(object, method, wrapper) {
    var fn = object[method];
    return object[method] = function () {

        // bind를 활용하여 this를 유지
        return wrapper.apply(this, [fn].concat(
        // return wrapper.apply(this, [fn.bind(this)].concat(
            Array.prototype.slice.call(arguments)
        ));
    };
}
```

---

### 7.3.4 래퍼 (2/2)

```javascript
Function.prototype.original = function (value) {
    this.value = value;
    console.log("value : " + this.value);
};

var mywrap = wrap(Function.prototype, "original", function (orig_func, value) {
    this.value = 20;
    orig_func(value);
    console.log("wrapper value : " + this.value);
});

var obj = new mywrap("zzoon");
// value : zzoon
// wrapper value : 20
// 원래 의도는 original의 로직을 보완하려고 했던것인데
// this.value가 바뀌었음
```

---

### 7.3.5 반복 함수
#### 7.3.5.1  each
- 배열의 각 요소 혹은 객체의 각 프로퍼티를 하나씩 꺼내서 차례대로 특정 함수에 인자로 넣어 실행키시는 역할
- 보통 `each` 혹은 `forEach`라는 이름으로 제공

```javascript
function each(obj, fn, args) {
    if(obj.length == undefined)
        for ( var i in obj ) fn.apply(obj[i], args || [i, obj[i]]);
    else
        for ( var i = 0 ; i < obj.length ; i++) 
            fn.apply(obj[i], args || [i, obj[i]]);
    return obj;
}
each([1,2,3], function (idx, num) {
    console.log(idx + ": " + num);
}); // 0: 1, 1:2, 2:3
var zzoon = {name : "zzoon", age : 30, sex : "male"};
each(zzoon, function (idx, value) {
    console.log(idx + ": " + value);
}); // name: zzoon, age: 30, sex: male
```

---

#### 7.3.5.2 map
- 배열의 각 요소를 꺼내서 사용자 정의 함수를 적용시켜 새로운 값을 얻은 후, 새로운 배열에 넣는다.

```javascript
Array.prototype.map = function (callback) {
    // this가 null인지 배열인지 체크
    // callback이 함수인지 체크
    var obj = this;
    var value, mapped_value;
    var A = new Array(obj.length);

    for( var i = 0; i < obj.length; i++) {
        value = obj[i];
        mapped_value = callback.call(null, value);
        A[i] = mapped_value;
    }
    return A;
};

var arr = [1,2,3];
var new_arr = arr.map(function (value) {
    return value*value;
});
console.log(new_arr);   // [1, 4, 9]
```

---

#### 7.3.5.3 reduce

- 배열의 각 요소를 ㄱ하나씩 꺼내서 사용자의 함수를 적용시킨 뒤, 그 값을 계속해서 누적시키는 함수

```javascript
Array.prototype.reduce = function (callback, memo) {
    var obj = this;
    var value, accumulated_value = 0;

    for( var i = 0; i< obj.length; i++) {
        value = obj[i];
        accumulated_value = callback.call(null, accumulated_value, value);
    }
    return accumulated_value;
};

var arr = [1, 2, 3];
var accumulated_val = arr.reduce(function (a, b) {
    return a + b * b;
});

console.log(accumulated_val);   // 14 <= 0 + 1 + 2*2 + 3*3
```