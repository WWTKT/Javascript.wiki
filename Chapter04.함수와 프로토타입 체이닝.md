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

#### 4.4.2.4 call과 apply 메서드를 이용한 명시적인 this 바인딩
 ````javascript
 ````
 
 ---
 

### 4.4.3 함수 리턴
 1. 일반 함수나 메서드는 리턴값을 지정하지 않을 경우, `undefined` 값이 리턴
 2. 생성자 함수에서 리턴값을 지정하지 않을 경우 `생성된 객체`가 리턴
 ````javascript
 ````
 
 ---
 
 ### 4.4.3.1 일반 함수나 메서드는 리턴값을 지정하지 않을 경우, `undefined` 값이 리턴
 
 ````javascript
 ````
 
 ---
 
 ### 4.4.3.2 생성자 함수에서 리턴값을 지정하지 않을 경우 `생성된 객체`가 리턴
 
 ````javascript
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
 
 ````javascript
 ````
 
 ---
 
 ### 4.5.2 객체 리터럴 방식으로 생성된 객체의 프로토타입 체이닝
 
 ````javascript
 ````
 
 ---
 
 ### 4.5.3 생성자 함수로 생성된 객체의 프로토타입 체이닝
 
 ````javascript
 ````
 
 ---
  ### 4.5.2 객체 리터럴 방식으로 생성된 객체의 프로토타입 체이닝
 
 ````javascript
 ````
 
 ---
 
 ### 4.5.3 생성자 함수로 생성된 객체의 프로토타입 체이닝
 
 ````javascript
 ````
 
 ---
 
 ### 4.5.4 프로토타입 체이닝 종점
 
 ````javascript
 ````
 
 ---
 
 ### 4.5.5 기본 데이터 타입 확장
 
 ````javascript
 ````
 
 ---
 
 ### 4.5.6 프로토타입도 자바스크립트 객체
 
 ````javascript
 ````
 
 ---
 
 ### 4.5.7 프로토타입 메서도와 this 바인딩
 
 ````javascript
 ````
 
 ---
 
 ### 4.5.8 디폴트 프로토타입은 다른 객체로 변경이 가능
 
 ````javascript
 ````
 
 ---
 
 ### 4.5.9 객체의 프로퍼티 읽기나 메서드를 실행할 때만 프로토타입 체이닝 동작
 
 ````javascript
 ````
 
 ---