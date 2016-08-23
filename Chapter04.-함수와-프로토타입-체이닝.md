# 4 함수와 프로토타입 체이닝
Tony@kakao**bank**  
Kenny@kakao**bank**

---

## 다룰 내용
- 함수 생성
- 함수 객체
- 다양한 함수 형태
- 함수 호출과 this
- 프로토타입과 프로토타입 체이닝

---
## 4.1 함수 정의
함수를 생성하는 방법 3가지
- 함수 선언문 (function statement)
- 함수 표현식 (function expression)
- `Function()` 생성자 함수

---

### 4.1.1 함수 리터럴

1. function 키워드: 함수 리터럴은 `function`키워드로 시작
2. 함수명: 함수명은 선택사항(익명함수)
3. 매개변수 리스트: 매개변수 타입을 기술하지 않음
4. 함수 몸체: 실행되는 코드 부분

```
    1     2   3
fucntion add(x,y) {
	4
	return x+y;
}
```

---

### 4.1.2 함수 선언문 방식으로 함수 생성하기
- 반드시 함수명이 정의되어 있어야 함
- `function`이라는 키워드를 명시적으로 사용
- 리턴값과 매개변수로 넘기는 값에 변수 타입을 기술하지 않음

```javascript
// add() 함수 선언문
function add(x, y) {
	return x + y;
}

console.log(add(3, 4));	// 7
```

---

### 4.1.3 함수 표현식 방식으로 함수 생성하기 (익명함수)
- 함수도 하나의 값으로 취급됨
- 함수도 숫자나 문자열처럼 변수에 할당하는 것이 가능
- 함수표현식: 함수 리터럴로 하나의 함수를 만들고, 여기서 생성된 함수를 변수에 할당하여 함수를 생성하는 것

```javascript
// add() 함수 표현식
var add = function(x, y) {
    return x+y;
};

var plus = add;

console.log(add(3,4));  // 7
console.log(plus(5,6)); // 11
```

---

### 4.1.3 함수 표현식 방식으로 함수 생성하기 (기명함수)
- 함수 이름이 포함된 함수 표현식
- 함수를 재귀적으로 호출하거나 디버거 등에서 함수를 구분할 때 사용

```javascript
var factorialVar = function factorial(n) {
    if(n <= 1) {
        return 1;
    }
    return n * factorial(n - 1);
};

console.log(factorialVar(3));   // 6
console.log(factorial(3));
// Uncaught ReferenceError: factorial is not defined(…)
```

---

###  [참고] 함수선언문과 함수표현식에서의 세미콜론(;)
- 선언문 방식으로 선언된 함수의 경우는 함수끝에 세미콜론을 붙이지 않음
- 함수표현식 방식의 경우라면 세미콜론을 붙이는 것을 권장

```javascript
var func = function () {
    return 42;
}
(function() {
    console.log("function called");
})();
// Uncaught TypeError: (intermediate value)(...) is not a function(…)
```
[참조] [Airbnb JavaScript 스타일가이드](https://github.com/tipjs/javascript-style-guide)

---

### 4.1.4 Function() 생성자 함수를 통한 함수 생성하기
- 자바스크립트의 함수도 `Function()`이라는 기본 내장 생성자 함수로 생성된 객체임

```javascript
var add = new Function('x', 'y', 'return x + y');

console.log(add(3,4));      // 7
```
- 자주 사용되지 않음
- 다른 사람이 작성한 소스를 분석할때 나오는 경우가 있으므로 상식 수준으로 알아두면 됨

---

### 4.1.5 함수 호이스팅

- 함수 호이스팅: 함수 선언문 형태로 정의한 함수의 유효 범위는 코드의 맨 처음부터 시작
- 호이스팅의 원인: 자바스크립트의 변수 생성과 초기화의 작업이 분리되서 진행되기 때문임 (5장에서 자세히)

```
console.log(add(2,3));  // 5

// 함수 선언문 형태로 add() 함수 정의
function add(x, y) {
    return x + y;
}

console.log(add(3, 4)); // 7
```

> "함수 호이스팅은 함수를 사용하기 전에 반드시 선언해야 한다는 규칙을 무시하므로 코드의 구조를 엉성하게 만들 수도 있다." *더글라스 크락포드*

---

## 4.2 함수 객체: 함수도 객체다
### 4.2.1 자바스크립트에서는 함수도 객체다
- 코드 실행
- 프로퍼티를 가질 수 있음

```javascript
//함수 선언 방식으로 add()함수 정의
function add(x, y) {
    return x + y;
}


// add() 함수 객체에 result, status 프로퍼티 추가
add.result = add(3, 2);
add.status = 'OK';

console.log(add.result);    // 5
console.log(add.status);    // OK
```

---

### 4.2.2 자바스크립트에서 함수는 값으로 취급된다
일급객체 (First Class)
- 리터럴에 의해 생성
- 변수나 배열의 요소, 객체의 프로퍼티 등에 할당 가능
- 함수의 인자로 전달 가능
- 함수의 리턴값으로 리턴 가능
- 동적으로 프로퍼티를 생성 및 할당 가능

[참조] [wiki: 일급 객체](https://ko.wikipedia.org/wiki/%EC%9D%BC%EA%B8%89_%EA%B0%9D%EC%B2%B4)

---

#### 4.2.2.1 변수나 프로퍼티의 값으로 할당
```javascript
//변수에 함수 할당
var foo = 100;
var bar = function() {return 100;};
console.log(bar());     // 100

// 프로퍼티에 함수 할당
var obj = {};
obj.baz = function () {
    return 200;
};
console.log(obj.baz()); // 200
```

---


#### 4.2.2.2 함수 인자로 전달
```javascript
// 함수 표현식으로 foo() 함수 생성
var foo = function (func) {
    func();
};

// foo() 함수 실행
foo(function () {
    console.log('Function can be used as the argument.');
});

// 결과 Function can be used as the argument.
```

---

#### 4.2.2.3 리턴값으로 활용

```javascript
// 함수를 리턴하는 foo() 함수 정의
var foo = function () {
    return function () {
        console.log('this function is the return value.');
    };
};

foo();      // 아무 값도 출력되지 않음
var bar = foo();
bar();      // this function is the return value.
```

---

### 4.2.3 함수 객체의 기본 프로퍼티

```javascript
function add(x, y) {
    return x+y;
}

console.dir(add);
```

> length와 prototype 프로퍼티를 가져야 한다.
> [*ECMA 15.3.3 Properties of the Function Constructor*](http://www.ecma-international.org/ecma-262/5.1/#sec-15.3.3)

---

#### 4.2.3.1 length 프로퍼티
- ECMAScript에서 정한 모든 함수가 가져야 하는 표준 프로퍼티
- 함수가 정상적으로 실행될 때 기대되는 인자의 개수

```javascript
function func0() {
}

function func1(x) {
    return x;
}

function func2(x , y) {
    return x + y;
}

function func3(x, y, z) {
    return x + y + z;
}

console.log('func0.length - ' + func0.length);  // func0.length - 0
console.log('func1.length - ' + func1.length);  // func1.length - 1
console.log('func2.length - ' + func2.length);  // func2.length - 2
console.log('func3.length - ' + func3.length);  // func3.length - 3
```
---

#### 4.2.3.2 prototype 프로퍼티
- 함수가 생성될 때 만들어짐
- constructor 프로퍼티 하나만 있는 객체를 가리킴

```javascript
// My function() 함수 정의
function myFunction() {
    return true;
}

console.dir(myFunction.prototype);
// constructor와 __proto__를 가진 Object

console.dir(myFunction.prototype.constructor);
// myFunction() 함수를 가리킴
```

---

## 4.3 함수의 다양한 형태
### 4.3.1 콜백 함수
- 함수이름은 선택사항 (익명항수)
- 익명함수의 대표적인 용도가 **콜백함수**
- 콜백함수의 대표적인 사용 예가 자바스크립트에서의 이벤트 핸들러 처리

```html
<!DOCTYPE html>
<html lang="en">
<body>
    <script>
        // 페이지 로드 시 호출될 콜백 함수
        window.onload = function () {
            alert('This is the callback function.');
        };
    </script>
</body>
</html>
```

---

### 4.3.2 즉시 실행 함수

- 함수를 정의함과 동시에 바로 실행하는 함수
- 최초 한 번의 실행만을 필요로 하는 초기화 코드 부분에 사용
- jQuery와 같은 자바스크립트 라이브러리나 프레임워크 소스들에서 사용
- 자바스크립트에서는 함수 유효 범위를 지원하는데, 라이브러리 코드를 이렇게 즉시 실행 함수 내부에 정의해두게 되면 라이브러리 내의 변수들은 함수 외부에서 접근할 수 없음

```javascript
(function (name) {
    console.log('This is the immediate function --> ' + name);
})('foo');
// This is the immediate function --> foo
```

---

### 4.3.3 내부 함수
- 함수 내부에 정의된 함수
- *클로저*를 생성하거나 부모 함수 코드에서 외부에서의 접근을 막고 독립적인 헬퍼 함수를 구현하는 용도
- 내부 함수에서는 자신을 둘러싼 부모 함수의 변수에 접근이 가능
- 내부 함수는 일반적으로 부모 함수 내부에서만 호출이 가능

```javascript
function parent() {	// parent() 함수 정의
    var a = 100;
    var b = 200;

    function child() {     // child() 내부 함수 정의
        var b = 300;
        console.log(a); // 100 
        console.log(b); // 300
    }
    child();
    console.log(b); // 200
}
parent();
child();    // Uncaught ReferenceError: child is not defined(…)
```

---


### 4.3.4 함수를 리턴하는 함수
- 함수는 일급 객체이므로 일반 값처럼 함수 자체를 리턴할 수 있음
- 함수를 호출함과 동시에 다른 함수로 바꿀 수 있음
- 자기 자신을 재정의하는 함수를 구현할 수 있음

```javascript
var self = function () {
    console.log('a');
    return function () {
        console.log('b');
    };
};

self = self();  // a
self(); // b - 리턴받은 새로운 함수 호출
```

---

##  4.4 함수 호출과 this

### 4.4.1 arguments 객체
- 함수 호출시 함수형식에 맞춰 호출하지 않아도 됨 - 자유로은 특성의 언어.
- 함수 호출시 넘겨지지 않은 인자에 대해서는 `undefined`가 할당되고, 초과된 인수는 무시.
- 이 때, 호출된 인수의 개수를 확인해야 할 때 `arguments` 객체 사용.
- 함수 호출시 암묵적으로 `arguments` 객체와 `this` 인자가 함수 내부로 전달.
- `arguments` 객체는 인자들을 `배열`형태로 저장함 - 유사배열객체
- 유사배열객체 : length 프로퍼티가 있지만, 배열 메서드 사용X
````javascript
/**
 * Created by kenny.k on 2016. 8. 16..
 */
/*
 * 1. 함수 호출시 함수 형식에 맞춰 호출하지 않아도 됨
 */
console.log ( "__KENNY__ 1. 함수 호출시 함수 형식에 맞춰 호출하지 않아도 됨");
function func ( arg1, arg2 ) {
    console.log ( arg1, arg2 );
}

func();         // undefined
func(1);        // 1 undefined
func(1,2);      // 1 2
func(1,2,3);    // 1 2


/*
 * 2. arguments 객체 확인
 */
console.log ( "__KENNY__ 2. arguments 객체 확인");
function add ( a, b ) {
    // 암묵적으로 함수 호출시 arguments 객체가 전달됨
    console.dir ( arguments );  // callee 프로퍼티 : 현재 실행중인 함수의 참조값( add() )
    return a + b;
}

console.log ( add(1) );         // NaN
console.log ( add(1,2) );       // 3
console.log ( add(1,2,3) );     // 3



/*
 * 3. arguments 객체의 활용
 */
console.log ( "__KENNY__ 3. arguments 객체의 활용");
// sum() 함수에 인자를 명시적으로 기술하지 않았음
function sum() {
    var result = 0;

    for ( var i = 0 ; i < arguments.length ; i++ ) {
        result += arguments[i];
    }

    return result;
}

console.log ( sum(1,2,3) );                 // 6
console.log ( sum(1,2,3,4,5,6,7,8,9) );     // 45

````
 
---
 
### 4.4.2 호출 패턴과 this 바인딩
- 함수가 호출되는 방식에 따라, this가 참조하는 객체가 달라진다.

1. 객체의 `메서드를 호출`할 때 this 바인딩
2. `함수를 호출`할 때 this 바인딩
3. `생성자 함수`를 호출할 때 this 바인딩
4. `call과 apply메서드`를 이용한 명시적인 this 바인딩
 
---
 
#### 4.4.2.1 객체의 메서드 호출할 때 this 바인딩
- 메서드 내부에서 사용된 this는 **해당 메서드를 호출한 객체로 바인딩** 됨.

````javascript
/*
 * 1.객체의 메서드 호출할 때 this 바인딩
 */
console.log ( "__KENNY__ 1.객체의 메서드 호출할 때 this 바인딩");

var myObject = {
    name : 'foo'
    , sayName : function() {                // 익명함수
        console.log ( this.name );
    }
};

var otherObject = {
    name : 'bar'
};

otherObject.sayName = myObject.sayName;     // 두 객체가 동일한 익명함수를 참조함

myObject.sayName();     // foo
otherObject.sayName();  // bar
````
 
---
 
#### 4.4.2.2 함수를 호출할 때 this 바인딩
- 함수 내부코드에서 사용된 this는 **전역객체 바인딩** 됨.
- 브라우저에서의 전역객체는 `window` 객체 / Node.js 런타임환경에서는 `global` 객체.
- 자바스크립트의 모든 전역변수는 `전역객체의 프로퍼티`임.
- **내부함수 호출시**에도 이러한 특성은 동일함 - 내부함수에서의 this는 주의 필요!!
````javascript
/*
 * 전역객체(1)
 */
console.log ( "__KENNY__ 전역객체(1)");

var foo = "I'm foo";
console.log ( foo );            // I'm foo
console.log ( window.foo );     // I'm foo : WS에서는 에러 / 크롬에서는 정상



/*
 * 2.함수를 호출할 때 this 바인딩
 */
console.log ( "__KENNY__ 2.함수를 호출할 때 this 바인딩");

var test = 'This is test';
console.log ( window.test );    // This is test : WS에서는 에러 / 크롬에서는 정상

var sayFoo = function() {
    var test = "This is NOT test";

    console.log ( this.test );  // This is test
}

sayFoo();


/*
 * 2.내부함수에서의 this 바인딩
 */
console.log ( "__KENNY__ 2.내부함수에서의 this 바인딩");

var value = 100;

var myObject = {
    value : 1
    , func1 : function() {
        this.value += 1;
        console.log ( "func1() this.value : " + this.value);            // 2

        func2 = function() {
            this.value += 1;
            console.log ( "func2() this.value : " + this.value );       // 102

            func3 = function() {
                this.value += 1;
                console.log ( "func3() this.value : " + this.value );   // 103
            }

            func3();
        }

        func2();
    }
};

myObject.func1();
````
 
---

##### 4.4.2.2.1 내부함수의  this 바인딩 극복
- 내부함수의 this 바인딩 호출 패턴은 없음.
- 즉, 내부함수도 함수이므로 전역객체로 this 바인딩 됨.
- 내부함수의 한계를 극복하기 위해서는 this를 다른변수에 저장함 ( that )
- this 바인딩을 명시적으로 할 수 있는 `call()`, `apply()` 등을 제공.
- jQuery에서는 `bind()`를 통해 this 바인딩 가능.
````javascript
/*
 * 2.내부함수의 this 바인딩 한계 극복
 */
console.log ( "__KENNY__ 2.내부함수의 this 바인딩 한계 극복");

var value = 100;

var myObject = {
    value : 1
    , func1 : function() {
        var that = this;

        this.value += 1;
        console.log ( "func1() this.value : " + this.value);            // 2

        func2 = function() {
            that.value += 1;
            console.log ( "func2() this.value : " + that.value );       // 3

            func3 = function() {
                that.value += 1;
                console.log ( "func3() this.value : " + that.value );   // 4
            }

            func3();
        }

        func2();
    }
};

myObject.func1(); 
````
 
---
 
#### 4.4.2.3 생성자 함수를 호출할 때 this 바인딩
- 생성자함수 : 기존 함수에 new 연산자만 붙이면 생성자 함수로 동작
- 생성자함수를 구별하기 위해 첫문자를 `대문자`로 표기
- **생성자함수 동작 방식**
1. 빈 객체 생성 & this 바인딩
    1. 자신을 생성한 생성자함수의 prototype 프로퍼티가 가리키는 객체를 자신의 프로토타입 객체로 설정
    2. 생성된 빈 객체를 this로 바인딩
2. this를 통한 동적 프로퍼티 생성
3. 생성된 객체 리턴
    1. 생성자함수의 형태에 따라 동작방식이 다름.
    2. 생성자함수의 return이 없으면, this로 바인딩된 새로 생성된 객체를 리턴.
    3. return이 있으면, 해당 객체를 리턴.
````javascript
/*
 * 3.생성자 함수를 호출할 때 this 바인딩
 *     1) new Person()으로 생성자함수 호출
 *     2) 빈 객체 생성
 *     3) 이 빈 객체는 Person()의 prototype 프로퍼티가 가리키는 Person.prototype 객체를 프로퍼타입 객체로 가짐
 *     4) this.name으로 동적 프로퍼티 생성
 *     5) 생성된 객체를 리턴
 */
console.log ( "__KENNY__ 3.생성자 함수를 호출할 때 this 바인딩")

var Person = function ( name ) {
    this.name = name;
};

var foo = new Person ( "foo" );
console.log ( foo.name );
````
 
---
 
##### 4.4.2.3.1 객체 리터럴 방식과 생성자함수를 통한 객체생성 방식의 차이
1. 객체의 재생성
	1. 객체리터럴로 생성한 객체는 같은 형식의 객체를 재생성할 수 없음.
	2. 생성자함수는 인자를 무엇으로 넘기느냐에 따라 같은 형식의 객체를 재생성 가능.
2. 객체의 프로토타입객체
	1. 객체리터럴은 Object.prototype : 객체리터럴은 내부적으로 Object() 생성자 사용.
	2. 생성자함수는 생성자함수명.prototype ( ex. Person.prototype )
````javascript
/*
 * 3.1 객체생성의 두가지 방법 ( 리터럴 vs 생성자함수 )
 */
console.log ( "__KENNY__ 3.1 객체생성의 두가지 방법 ( 리터럴 vs 생성자함수 )");

// 리터럴방식
var foo = {
    name : 'foo'
    , age : 35
    , gender : 'man'
};

console.dir ( foo );

// 생성자함수
function Person ( name, age, gender ) {
    this.name = name;
    this.age = age;
    this.gender = gender;
}

var bar = new Person ( 'bar', 32, 'man' );
var baz = new Person ( 'baz', 33, 'man' );

console.dir ( bar );    // Person
console.dir ( baz );    // Person
````
---

##### 4.4.2.3.1 생성자함수를 new 없이 호출할 경우
````javascript
/*
 * 3.2 new를 안붙이고 생성자함수 호출
 */
console.log ( "__KENNY__ 3.2 new를 안붙이고 생성자함수 호출");

var qux = Person ( 'qux', 20, 'man' );

console.log ( qux );                // undefined
console.log ( window.name );        // qux
console.log ( window.age );         // 20
console.log ( window.gender );      // man



/*
 * 3.2의 문제 해결 - 더글라스 크락포드 패턴
 */
function A ( arg ) {
    if ( !(this instanceof arguments.callee) ) {
        return new A(arg);
    }

    this.value = arg ? arg : 0;
}

var a = new A(100);
var b = A(10);

console.log ( a.value );        // 100
console.log ( b.value );        // 10
console.log ( window.value );   // undefined
````
---

#### 4.4.2.4(1) call과 apply 메서드를 이용한 명시적인 this 바인딩
- 위 3가지 방법 이외에, 명시적으로 this 바인딩을 할 수 있음.
- Function.prototype의 기본 메서드인 apply()와 call()을 이용함.
- apply()와 call()은 넘겨받는 인자의 형태만 다름.
- apply()와 call()의 본질은 함수호출임.
````javascript
function.apply ( thisArg, argArray );
````
1. thisArg 객체를 this에 바인딩
2. argArray 배열객체를 함수의 인자로 전달
3. apply()의 본질은 function()의 호출임.
  
----

#### 4.4.2.4(2) call과 apply 메서드를 이용한 명시적인 this 바인딩
- Person1() 함수를 호출하면서 명시적으로 this에 foo객체를 바인딩
- Person1() 함수 호출시 인자는, apply()의 두번째 인자인 배열객체의 항목들이 전달됨.
- apply()는 두번째인자를 배열로, call()은 함수전달인자를 개별로 기술함.
````javascript
/*
 *  1. Apply()를 통한 명시적인 this 바인딩
 *
 */
// 함수 선언
function Person1 ( name, age, gender ) {
    this.name = name;
    this.age = age;
    this.gender = gender;
}

// 빈 객체 생성
var foo = {};

// this로 foo객체 전달
Person1.apply ( foo, ['kenny', 23, 'man'] );

console.dir ( foo );    // foo 객체에 name, age, gender 프러퍼티가 생김

````

----

#### 4.4.2.4(3) call과 apply 메서드를 이용한 명시적인 this 바인딩
- 유사배열객체에서 배열메서드를 사용할때 유용함.
- Array.prototype.slice() 메서드를 호출하고, 이 때의 this 바인딩은 arguments로 한다.
````javascript
/*
 *  2. apply() 메서드를 활용한 arguments 객체의 배열 표준 메서드 활용
 */
// 함수 선언
function myFunction1() {
    console.dir(arguments);     // 유사배열객체

    // arguments.shift();       // 에러 발생

    var args = Array.prototype.slice.apply(arguments);
    console.dir ( args );       // 배열객체
}

myFunction1 ( 1, 2, 3 );
````

----
 

### 4.4.3 함수 리턴
1. 일반 함수나 메서드는 리턴값을 지정하지 않을 경우, `undefined` 값이 리턴
2. 생성자 함수에서 리턴값을 지정하지 않을 경우 `생성된 객체`가 리턴

---
 
### 4.4.3.1 일반 함수나 메서드는 리턴값을 지정하지 않을 경우, `undefined` 값이 리턴
````javascript
// 함수 리터럴
var noReturnFunc = function() {
    console.log ( 'This function has no return statement.' );
};

var result = noReturnFunc();
console.log ( result );         // undefined
````
 
---
 
### 4.4.3.2 생성자 함수에서 리턴값을 지정하지 않을 경우 `생성된 객체`가 리턴
- return에 객체를 명시적으로 기술하면, 해당 객체가 리턴됨.
- return에 기본타입 변수를 기술하면, `생성된 객체`가 리턴됨.
````javascript
// 객체를 리턴하는 함수
function Person1 ( name, age, gender ) {
    this.name = name;
    this.age = age;
    this.gender = gender;

    return { name : 'bar', age : 20, gender : 'woman' };
}

var foo = new Person1 ( 'kenny', 23, 'man' );
console.dir ( foo );        // bar 객체


// 기본타입을 리턴하는 함수
function Person2 ( name, age, gender ) {
    this.name = name;
    this.age = age;
    this.gender = gender;

    return 100;
}

var foo = new Person2 ( 'kenny', 23, 'man' );
console.dir ( foo );        // Person2 객체
````
 
---
 
## 4.5 프로토타입 체이닝
1. 프로토타입의 두가지 의미
2. 객체 리터럴 방식으로 생성된 객체의 프로토타입 체이닝
3. 생성자 함수로 생성된 객체의 프로토타입 체이닝
4. 프로토타입 체이닝 종점
5. 기본 데이터 타입 확장
6. 프로토타입도 자바스크립트 객체
7. 프로토타입 메서도와 this 바인딩
8. 디폴트 프로토타입은 다른 객체로 변경이 가능
9. 객체의 프로퍼티 읽기나 메서드를 실행할 때만 프로토타입 체이닝 동작
````javascript
````
 
---
 
### 4.5.1 프로토타입의 두가지 의미
- 자바스크립트는 `프로토타입기반 객체지향프로그래밍`을 지원함.
- 자바스크립트는 `클래스`의 개념이 없음.
- 자바스크립트 OOP에서의 핵심개념은 `프로토타입`과 `프로토타입 체이닝`임.
- 대신에, 객체 리터럴이나 생성자 함수를 통해 객체를 생성함.
- 이렇게 생성된 객체는 부모객체의 프로퍼티나 메서드를 상속받아 사용가능함.
- 모든 객체는 자신의 부모객체(프로토타입객체)를 가리키는 숨겨진 프로퍼티가 있음 ( `암묵적 프로토타입 링크`, `[[Prototype 링크]]` )
 
---

#### 4.5.1.1 prototype 프로퍼티와 [[Prototype]] 링크(1)
- prototype 프로퍼티 : 함수객체의 기본 프로퍼티.
- [[Protoytpe]] 링크 : 자신의 부모객체를 가리키는 프로퍼티. 모든 객체가 가지고 있음.
- 모든 객체는 자신을 생성한 생성자함수의 `prototype 프로퍼티`가 가리키는 `프로토타입객체`를 자신의 부모 객체로 설정하는 `[[Prototype 링크]]`에 연결한다.
````javascript
// 함수 선언
function Person ( name ) {
	this.name = name;
}

// 객체 생성
var foo = new Person ( 'foo' );

console.dir ( Person );		// prototype 프로퍼티가 Person.prototype을 가리키는 함수객체
console.dir ( foo );		// Person.prototype을 [[Protype 링크]]로 갖는 개체
````
---

#### 4.5.1.1 prototype 프로퍼티와 [[Prototype]] 링크(1)
- 객체를 생성하는 것은 생성자 함수의 역할이지만,
- 생성된 객체의 부모역할을 하는것은 생성자 자신이 아닌, `prototype 객체`가 가리키는 `프로토타입 객체`임.
- [[Prototype 링크]]를 크롬이나 파이어폭스에서는 `__proto__` 로 명시함.

---
 
### 4.5.2 객체 리터럴 방식으로 생성된 객체의 프로토타입 체이닝(1)
- 프로토타입 체이닝 : 특정 객체의 프로퍼티나 메서드에 접근하려고 할 때, 해당 프로퍼티나 메서드가 없다면 `[[Prototype]]링크`를 따라 자신의 부모역할을 하는 `프로토타입 객체`의 프로퍼티를 차례대로 검색하는 것을 말함.

---

### 4.5.2 객체 리터럴 방식으로 생성된 객체의 프로토타입 체이닝(2)
- 객체 리터럴 : 내부적으로 Object() 생성자로 객체를 생성함.
- Object() 생성자함수의 prototype 프로퍼티는, `Object.prototype` 객체를 가리킴.
- Object() 생성자함수로 생성된 객체의 `[[Prototype 링크]]`는 `Object.prototype`를 가리킴.
- 생성된 객체의 프로퍼티 호출시, 생성된 객체에 해당 프로퍼티가 없으면 부모의 프로퍼티를 검색함.
- `hasOwnProperty()` 메서드는 `Object.prototype`에서 제공하는 메서드임.
- `sayNickName()` 메서드는 myObject와 Object.prototype에 모두 존재하지 않는 프로퍼티이기에 에러남.
- 프로토타입 체이닝 : myObject --> Object.prototype 

````javascript
// 객체 리터럴
var myObject = {
	name : 'foo'
    , sayName : function () {
    	console.log ( 'My Name is ' + this.name );
    }
};

myObject.sayName();											// foo
console.log ( myObject.hasOwnProperty ( 'name' ) );			// true, 에러 안남
console.log ( myObject.hasOwnProperty ( 'nickname' ) );		// false, 에러 안남
myObject.sayNickName();										// 에러
````
 
---
 
### 4.5.3 생성자 함수로 생성된 객체의 프로토타입 체이닝
- 객체 리터럴 방식과 프로토타입 체이닝에 차이가 있음.
- 하지만, `모든 객체는 자신을 생성한 생성자 함수의 prototype 프로퍼티가 기리키는 객체를 자신의 프로토타입 객체로 취급한다`는 기본 원칙을 지킴.
- 프로토타입 체이닝 : foo --> Person2.prototype --> Object.prototype
````javascript
// 함수 선언
function Person2 ( name, age, gender ) {
	this.name = name;
    this.age = age;
    this.gender = gender;
}

// foo 객체 생성
var foo = new Person2 ( 'foo', 30, 'man' );

console.log ( foo.hasOwnProperty ( 'name' ) );		// true, foo --> Person2.prototype --> Object.prototype 프로토타입 체이닝 발생
````
---
 
### 4.5.4 프로토타입 체이닝 종점
- `Object.prototype` 객체가 `프로토타입 체이닝`의 종점.
- 모든 객체가 `Object.prototype` 객체의 프로퍼티가 메서드에 접근 가능하고, 공유가 가능.
- 자바스크립트 빌트인 객체인 `Object.prototype` 객체에 기본 메서드들이 정의되어 있음.
- ex) hasOwnProperty(), isPrototypeOf() 등
 
---
 
### 4.5.5 기본 데이터 타입 확장
- 자바스크립트의 숫자, 문자열, 배열 등의 기본 메서드들은, 이들의 프로토타입 객체인 `Number.prototype`, `String.prototype`, `Array.prototype`에 정의되어 있음.
- 이들 `기본 내장 프로토타입 객체`들도 `Object.prototype`과 프로토타입 체이닝 됨.
- `기본 내장 프로토타입 객체`에 프로퍼티 추가,변경,삭제가 가능함.
````javascript
// testMethod 메서드 추가
String.prototype.testMethod = function () {
	console.log ( 'This is testMethod()' );
};

var str = 'this is test';
str.testMethod();					// This is testMethod()

console.dir ( String.prototype );	// testMethod 프로퍼티가 있는 String.prototype
````
 
---
 
### 4.5.6 프로토타입도 자바스크립트 객체
- 프로토타입 객체 : constructor 프로퍼티만 가진 객체.
- 프로토타입 객체도 `객체`이므로 동적으로 프로퍼티의 `추가,변경,삭제`가 가능함.
````javascript
// 함수 선언
function Person3 ( name ) {
	this.name = name;
}

// foo 객체 생성
var foo = new Person3 ( 'foo' );

// foo.sayHello();					// 에러

Person3.prototype.sayHello = function() {
	console.log ( 'Hello' );
};

foo.sayHello();						// Hello
````
 
---
 
### 4.5.7 프로토타입 메서도와 this 바인딩
- 프로토타입 객체는 `메서드`를 가질 수 있음.
- 이 `프로토타입 객체 메서드`에서의 this 바인등은 `객체의 메서드를 호출할 때의 this 바인딩` 룰을 그대로 따름.
````javascript
// 함수 선언
function Person4 ( name ) {
	this.name = name;
}

Person4.prototype.getName = function () {
	return this.name;
};

var foo = new Person4 ( 'foo' );				// 프로토타입 체이닝 : foo --> Person4.prototype --> Object.prototype
console.log ( foo.getName() );					// foo

Person4.prototype.name = 'person4';
console.log ( Person4.prototype.getName() );	// person4
````
 
---
 
### 4.5.8 디폴트 프로토타입은 다른 객체로 변경이 가능
- 함수를 생성할 때, 함수와 연결되는 `디폴트 프로토타입 객체`를 다른 객체로 변경 가능.
- 이러한 특징으로 `객체지향의 상속`을 구현.
- 주의 : 생성자 함수의 프로토타입 객체가 변경되면, `변경된 이후`에 생성되는 객체들은 변경된 객체로 [[Prototype 링크]]가 연결되고 `그 이전의 객체`들은 기존의 프로토타입 객체로 링크를 유지한다. 
````javascript
// 함수 생성
function Person5 ( name ) {
	this.name = name;
}

console.log ( Person5.prototype.constructor );			// function Person5를 가리킴

// foo 객체 생성
var foo = new Person5 ( 'foo' );
console.log ( foo.country );							// undefined

// 디폴트 프로토타입 변경
Person5.prototype = {
	country : 'korea'
};
console.log ( Person5.prototype.constructor );			// PC : Object.prototype의 constructor인 Object()를 가리킴

// bar 객체 생성
var bar = new Person5 ( 'bar' );
console.log ( foo.country );							// undefined
console.log ( bar.country );							// korea
console.log ( foo.constructor );						// PC : Person5
console.log ( bar.constructor );						// PC : Object
````
  
---
 
### 4.5.9 객체의 프로퍼티 읽기나 메서드를 실행할 때만 프로토타입 체이닝 동작
- 객체의 프로퍼티를 읽거나, 메서드를 실행할때만 `프로토타입 체이닝`이 동작함.
- 반대로 프로퍼티에 쓰기를 하면, `프로토타입 체이닝`은 동작 안함. 동적으로 객체의 프로퍼티를 추가함.  
````javascript
// 함수 선언
function Person6 ( name ) {
	this.name = name;
}

Person6.prototype.country = 'korea';

var foo = new Person6 ( 'foo' );
var bar = new Person6 ( 'bar' );

console.log ( foo.country );			// korea
console.log ( bar.country );			// korea

foo.country = 'USA';					// 프로퍼티 동적 생성

console.log ( foo.country );			// USA
console.log ( bar.country );			// korea
````
 
---