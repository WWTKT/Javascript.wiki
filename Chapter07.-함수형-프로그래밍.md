# 7. 함수형 프로그래밍
Tony@kakao**bank**  
Kenny@kakao**bank**

---

## 7.1 함수형 프로그래밍의 개념(1)
- 함수형 프로그래밍이란?
    * 함수의 조합으로 작업을 수행함을 의미.
    * 작업에 필요한 데이터와 상태가 변하지 않음.
    * 순수함수, 고계함수와 같은 함수로 구성됨.
    * 모듈화가 뛰어남.

---

## 7.1 함수형 프로그래밍의 개념(2)

````Javascript
// 수도코드
f1 = encrypt1;
f2 = encrypt2;
f3 = encrypt3;

pure_value = 'kenny';

encrytped_value = get_encrypted(f1);
encrytped_value = get_encrypted(f2);
encrytped_value = get_encrypted(f3);
````
1. 순수함수
    - f1,f2,f3
    - 외부(pure_value)에 아무런 영향을 미치지 않음.
2. 고계함수
    - get_encrypted
    - 함수를 하나의 값으로 간주하여 함수의 인자 혹은 반환값으로 사용할 수 있는 함수.
3. 모듈화
    - 데이터는 그대로 두고, f1 / f2 / f3만을 변경함으로써 다양한 기능 구현 가능.
    - 순수함수의 조건을 충족하는 함수 구현으로 모듈 집약적 프로그래밍 가능.

---

## 7.1 함수형 프로그래밍의 개념(3)
1. 명령형 프로그래밍
    - 컴퓨터가 수행하는 일의 명령을 순서대로 기술하는 프로그래밍
2. 함수 vs 프로시저
    - 함수 : 입력값을 받아 출력값을 계산. 출력값 산출에 의미가 있음.
    - 프로시저 : 특정 작업을 수행하는 여러가지 명령이 기술되어 있는 함수.

````Javascript
int ret = printf ( "print this to screen" );
````

- printf()의 리턴값에는 큰 의미가 없음. 확인의 용도.
- printf()가 수행하는 역할(콘솔 출력)에 의미가 있음 --> 프로시저

---

## 7.2 자바스크립트에서의 함수형 프로그래밍
1. JS에서 함수형 프로그래밍이 가능한 이유
    - 일급객체로써의 함수
    - 클로저

````javascript
// 순수함수1
var f1 = function ( input ) {
  var result;
  result = 1;
  return result;
};

// 순수함수2
var f2 = function ( input ) {
  var result;
  result = 2;
  return result;
};

// 순수함수3
var f3 = function ( input ) {
  var result;
  result = 3;
  return result;
};

// 고계함수
var get_encrypted = function ( func ) {
  // 자유변수
  var str = "kenny";

  // 클로저
  return function() {
    return func.call ( null, str );
  }
};

var encrypted_value = get_encrypted(f1)();
console.log ( encrypted_value );

var encrypted_value = get_encrypted(f2)();
console.log ( encrypted_value );

var encrypted_value = get_encrypted(f3)();
console.log ( encrypted_value );
````

- 데이터(str)을 자유변수(클로저)로 구현함으로써, 순수함수(f1/f2/f3)에서 변경불가하게 구현.

---

## 7.2.1 배열의 각 원소 총합 구하기(1) - 명령형 프로그래밍
- 명령형 프로그래밍으로 구현

````javascript
function sum ( arr ) {
  var len = arr.length;
  var i = 0;
  var sum = 0;

  for ( i = 0 ; i < len ; i++ ) {
    sum += arr[i]
  }

  return sum;
}

var arr = [1,2,3,4];
console.log ( sum(arr) );   // 10
````

- 만약, 로직이 변경되어 곱셈연산이 필요하면 mul ( arr )와 같은 함수 구현 필요.
- 동일한 로직이 반복됨 ( 변수선언, for문 등 ) --> 함수형 프로그래밍으로 제거 가능.

---

## 7.2.1 배열의 각 원소 총합 구하기(2) - 함수형 프로그래밍
- 함수형 프로그래밍으로 구현

````javascript
// 고계함수
function reduce ( func, arr, memo ) {
  var len = arr.length;
  var i = 0;
  var result = memo;

  for ( i = 0 ; i < len ; i++ ) {
    result = func ( result, arr[i] );
  }

  return result;
}

var arr = [1,2,3,4];

// 순수함수1
var sum = function ( x, y ) {
  return x + y;
}

// 순수함수2
var mul = function ( x, y ) {
  return x * y;
}

console.log ( reduce ( sum, arr, 0 ) );   // 10
console.log ( reduce ( mul, arr, 1 ) );   // 24
````

---

## 7.2.2 팩토리얼 예제(1) - 일반
````javascript
function fact ( num ) {
  var val = 1;
  for ( var i = 2 ; i <= num ; i++ ) {
    val = val * i;
  }

  return val;
}

console.log ( fact(4) );  // 24
````

---

## 7.2.2 팩토리얼 예제(1) - 재귀함수
````javascript
function fact ( num ) {
  if ( num == 0 ) {
    return 1;
  } else {
    return num * fact ( num - 1 );
  }
}

console.log ( fact(4) );  // 24
````

---

## 7.2.2 팩토리얼 예제(1) - 함수형 프로그래밍
1. 메모이제이션 패턴 사용
    - 계산 결과를 저장해 놓아 이후 다시 계산할 필요없이 다시 사용할 수 있게 하는 패턴
    - 자유변수(cache)가 이에 해당

````javascript
// 즉시실행함수
var fact = function() {
  // 메모이제이션 패턴
  var cache = {'0' : 1};

  // 클로저
  var func = function(n) {
    var result = 0;

    if ( typeof ( cache[n] ) === 'number' ) {
      result = cache[n];
    } else {
      // 팩토리얼 재귀적 호출
      result = cache[n] = n * func ( n - 1 );
    }

    return result;
  }

  return func;
}();

console.log ( fact(10) );
console.log ( fact(20) );
````

* 10!를 수행 후 해당값은 캐쉬에 저장됨.
* 20!을 수행 시, 10!에 해당하는 값은 재계산하지 않고 캐시값을 참조.

---

## 7.2.2 피보나치수열 예제(1) - 일반 함수형 프로그래밍
````javascript
var fibo = function () {
  // 자유변수
  var cache = {'0' : 0, '1' : 1};

  // 클로저
  var func = function ( n ) {
    var result = 0;

    if ( typeof ( cache[n] ) === 'number' ) {
      result = cache[n];
    } else {
      result = cache[n] = func ( n - 1 ) + func ( n - 2 );
    }

    return result;
  };

  return func;
}();

console.log ( fibo ( 10 ) );  // 55 
````
---

## 7.2.2 피보나치수열 예제(1) - reduce()로 구현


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

