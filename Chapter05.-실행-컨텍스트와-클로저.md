#  5 실행 컨텍스트와 클로저
Tony@kakao**bank**  
Kenny@kakao**bank**

---

## 다룰 내용
1. 실행 컨텍스트`Execution context`의 개념
2. 활성 객체`Activation Object`와 변수 객체`Variable Object`
3. 스코프 체인`Scope chain`
4. 클로저`closure`

---

## 5.1 실행 컨텍스트의 개념
- 실행 컨텍스트 : Execution Context, 자바스크립트가 실행될 때 생성되는 `하나의 실행 단위`
- `실행 가능한 자바스크립트 코드 블록이 실행되는 환경`
- 실행 컨텍스트 스택 : 실행 컨택스트들이 쌓여있는 스택. 맨 위(top)의 실행 컨택스트가 현재 실행되고 있는 컨택스트를 의미함.

---

### 5.1.1 콜스택(Call Stack)과 실행 컨텍스트
- 콜스택 : C와 같은 언어에서 함수를 호출했을 때 해당 함수의 호출정보(지역변수, 인자 등)가 쌓여있는 스택을 의미함. C는 함수가 호출될때마다 이러한 `호출정보`가 스택형태로 쌓임.
- 여기서의 `호출정보`가 자바스립트에서는 `실행 컨텍스트`를 의미함.
- 콜스택은 자바스크립트의 `실행 컨택스트 스택`을 의미함.

---

### 5.1.2 실행 컨텍스트의 생성
1. `전역 코드`를 만났을 때
2. `eval() 함수`로 실행되는 코드를 만났을 때
3. `함수 안의 코드`를 실행할 때 : 함수를 호출했을 때

- 현재 실행되는 컨택스트에서 이 컨택스트와 관련 없는 코드가 실행되면, 새로운 컨택스트가 생성되어 스택에 들어가고 생성된 컨택스트로 제어권이 이동한다.
```` javascript
console.log ( "Global Context" );	// 1. 전역코드 실행 : 컨택스트 생성1

function Context1() {
	console.log ( "Context1" );
}

function Context2() {
	Context1();						// 3. 함수 호출 : 컨택스트 생성3
	console.log ( "Context2" );
}

Context2();							// 2. 함수 호출 : 컨택스트 생성2
````
---


## 5.2 실행 컨텍스트 생성 과정
1. `활성 객체` 생성 : `Activation Object`
2. `arguments 객체` 생성
3. `스코프 정보` 생성
4. 변수 생성 : Valuable Object
5. this 바인딩
6. 코드 실행
- `함수 호출시 생성되는 실행 컨택스트의 예`라고 생각하면 이해하기 쉬움.

---

### 5.2.1 활성 객체 생성
- 활성 객체 : `Activation Object`, 자바스크립트 엔진에서 **실행 컨택스트가 생성될 때 해당 컨택스트에서 실행에 필요한 여러정보를 담을 객체**를 생성하는데, 이를 `활성 객체`라고 한다.
- 이 객체에 매개변수, 사용자정의 변수, 객체 등이 저장된다.
- 자바스크립트 엔진에서만 접근가능하고, 사용자는 접근 할 수 없음.
- `활성객체` == `변수객체`

---

### 5.2.2 arguments 객체 생성
- 활성 객체의 arguments 프로퍼티로 생성된 arguments 객체를 참조.
````javascript
function execute ( param1, param2 ) {	// 1-0. 활성 객체의 정보
	var a = 1;							// 1-1. 활성 객체의 정보
    var b = 2;							// 1-2. 활성 객체의 정보
    
    function func() {					// 2. 함수 호출 : 실행 컨택스트3 실행 & 활성객체의 정보
    	return a + b;
    }
    
    return param1 + param2 + func();
}

execute ( 3, 4 );						// 1. 전역코드 실행 및 함수 호출 : 실행컨택스트1,2 생성
````
- arguments 객체는 param1 / param2를 배열형태로 가진 유사배열 객체

---

### 5.2.3 스코프 정보 생성
- `스코프 정보` : 현재 컨택스트의 유효범위를 나타냄.
- `활성객체` 생성 --> `arguments 객체 생성` 및 프로퍼티에 연결 --> `스코프 정보` 생성.
- 현재 실행중인 실행컨택스트 안에서 `연결리스트`와 유사한 형식으로 만들어짐.
- 스코프 안에서 특정 변수에 접근하려고 할때 이 `연결리스트`를 사용.
- `활성객체` 안에 `[[scope]]`라는 프로퍼티에 `연결리스트`가 참조됨.
- `스코프 체인` : **현재 컨택스트**의 변수뿐 아니라 **상위 컨택스트**의 변수에 접근 가능. 이 리스트에서 찾지 못하는 변수는 에러 처리됨.

---

### 5.2.4 변수 생성  
- 내부에서 사용하는 `지역변수`의 생성됨.
- 활성객체 안에 각각의 프로퍼티가 생성되고, 값이 할당됨.
- 값이 할당되지 않았으면, `undefined`가 할당됨 --> 함수 호출시 인자가 다 안들어올 수 있음.
````javascript
function execute ( param1, param2 ) {	
	var a = 1;							
    var b = 2;							
    
    function func() {					
    	return a + b;
    }
    
    return param1 + param2 + func();
}

execute ( 3, 4 );						
````
- param1, param2, a, b, func 프로퍼티가 생성되고 각각 `3, 4, undefined, undefined, func()`이 매핑됨.
- a, b는 표현식 실행 후 할당됨.
- 선언문으로 작성된 함수는 변수 생성시점에 해당 함수를 참조할 수 있음.

---

### 5.2.5 this 바인딩
- 4장에서의 this 바인딩 룰에 따라 this를 매핑함
- 함수 호출로 생성된 실행 컨택스트의 this는 `전역 객체`로 매핑됨.
- this가 참조하는 객체가 없으면, `전역 객체`를 참조함.

---

### 5.2.6 코드 실행
- 실행 컨택스트가 생성되고,
- 활성 객체가 만들어진 후,
- 코드에 있는 여러 표현식이 실행됨 : a, b에 값 할당 등
````javascript
function execute ( param1, param2 ) {	
	var a = 1;							
    var b = 2;							
    
    function func() {					
    	return a + b;
    }
    
    return param1 + param2 + func();
}

execute ( 3, 4 );						
````

---

### 5.2.7 전역 실행 컨텍스트 
- 일반적인 실행 컨택스트와는 차이가 있음.
- `전역 실행 컨택스트` : `전역코드`가 실행될 때 생성되는 실행 컨택스트
1. arguments 객체 없음.
2. 전역 객체 하나만을 스코프 체인에 가지고 있음.
3. 전역 실행 컨택스트의 `내부 함수는 탑 레벨의 함수`로 선언됨.
4. 전역 실행 컨택스트의 `활성 객체`가 `전역 객체`로 사용됨.

---

### 5.3 스코프 체인
- `스코프 체인`
   - **현재 컨택스트**의 변수뿐 아니라 **상위 컨택스트**의 변수에 접근하는 것.
   - 변수의 유효범위를 나타내는 스코프가 [[scope]] 프로퍼티로 각 함수 객체 내에서 연결 리스트 형식으로 관리되는데 이를 `스코프 체인` 이라고 함.
- `프로토타입 체인` : 접근하고자 하는 프로퍼티가 해당 객체에 없는 경우 부모객체의 프로퍼티를 참조하는 것.
- 자바스크립트에서의 유효 범위
   - {} / for{} / if{}와 같은 구문에 따른 유효범위 없음.
   - **오직 `함수`만이 유효범위의 한 단위가 됨**.
   - 각각의 함수는 `[[scope]]` 프로퍼티로 자신이 생성된 실행 컨택스트의 스코프 체인을 참고.
   - 함수가 실행되면 실행 컨텍스트 생성 --> 실행 컨택스트는 실행 함수의 `[[scope]]` 프로퍼티를 기반으로 새로운 스코프 체인을 생성
1. `전역 실행 컨텍스트`의 스코프 체인
2. `함수 실행 컨텍스트`의 스코프 체인

---

### 5.3.1 전역 실행 컨텍스트의 스코프 체인
1. 전역 실행 컨텍스트 생성
2. 활성 객체 생성
3. 스코프 정보 생성 - 참조할 상위 컨택스트가 없음
4. 스코프 체인은 자기자신 ( 전역객체 ) 만 가짐.
````javascript
var var1 = 1;
var var2 = 2;
console.log ( var1 );	// 1
console.log ( var2 );	// 2

````
---

### 5.3.2 함수를 호출한 경우 생성되는 실행 컨택스트의 스코프 체인
1. 전역 실행 컨택스트 생성
2. 활성 객체 생성
3. func() 함수 객체 생성
4. func() 함수 객체의 [[scope]] 프로퍼티는 전역 객체를 가리킴
5. func() 함수 실행
6. func 실행 컨택스트 생성
7. func의 스코프 체인([[scope]])은 실행된 함수의 [[scope]] 프로퍼티를 복사 후, 현재 생성된 활성 객체를 스코프 체인 맨 앞에 추가
````javascript
var var1 = 1;
var var2 = 2;

function func() {
	var var1 = 10;
    var var2 = 20;
    console.log ( var1 );	// 10
    console.log ( var2 );	// 20
}

func();
console.log ( var1 );		// 1
console.log ( var2 );		// 2
````
---

### 5.3.2.1 함수 호출시 스코프 체인 정리
1. 각 함수 객체는 `[[scope]]` 프로퍼티로 현재 컨택스트의 스코프 체인을 참조.
2. 함수 호출시 생성되는 컨택스트는 함수 객체의 `[[scope]]` 프로퍼티를 복사하고, 새롭게 생성된 활성 객체를 체인의 맨 앞에 추가.
3. `스코프 체인` = 현재 실행 컨택스트의 변수 객체 + 상위 컨택스트의 스코프 체인.
4. `스코프 체인`은 전역코드와 함수에서의 변수에 대한 유효 범위를 정의.
5. `프로토타입 체인`은 프로퍼티에 대한 접근 범위를 정의.
````javascript
var value = "value1";

function printValue () {
	return value;
}

function printFunc ( func ) {
	var value = "value2";
    console.log ( func() );
}

printFunc ( printValue );		// value1
````

---

### 5.3.2.2 함수 호이스팅의 이해 
````javascript
foo();										// type에러
bar();										// undefined

var foo = function () {
	console.log ( "foo and x = " + x );
}

function bar() {
	console.log ( "bar and x = " + x );
}

var x = 1;
````

---

## 5.4 클로저
### 5.4.1 클로저의 개념

- 클로저: 이미 생명 주기가 끝난 외부 함수의 변수를 참조하는 함수
- 함수를 일급객체로 취급하기 때문에 가능 (return으로 함수를 전달)
- 자유변수`Free variable`: 클로저로 참조되는 외부 변수
> 클로저: 자유 변수에 엮여있는 함수

```javascript
function outerFunc() {
    var x = 10;                     // 자유 변수
    var innerFunc = function () {   // 클로저
        console.log(x);
    }
    return innerFunc;
}

var inner = outerFunc();
inner();        // 10
```

---

### 5.4.2 클로저의 활용
- 클로저는 성능적인 면과 자원적인 면에서 약간 손해를 볼수 있음
- 클로저를 잘 활용하려면 경험이 가장 중요하게 작용

#### 5.4.2.1 특정 함수에 사용자가 정의한 객체의 메서드 연결하기 (1/2)
```javascript
function HelloFunc() {
    this.greeting = "hello";        // this -> 객체를 가리킴
}

HelloFunc.prototype.call = function (func) {
    func ? func(this.greeting) : this.func(this.greeting);
};
var userFunc = function (greeting) {
    console.log(greeting);
};
function tonyFunc(greeting) { console.log(greeting + " tony"); }

var objHello = new HelloFunc(); // 객체 생성
objHello.func = userFunc;       // 객체의 func가 userFunc를 참조
objHello.call();        // hello
objHello.call(tonyFunc);    // hello tony
```

---

#### 5.4.2.1 특정 함수에 사용자가 정의한 객체의 메서드 연결하기 (2/2)

```javascript
function  saySomething(obj, methodName, name) {
    return (function (greeting) {
        return obj[methodName](greeting, name);
    });
}

function newObj(obj, name) {
    obj.func = saySomething(this, "who", name);
    return obj;
}

newObj.prototype.who = function (greeting, name) {
    console.log(greeting + " " + (name || "everyone"));
}

var obj1 = new newObj(objHello, "zzoon");
obj1.call();        // hello zzoon
```

---

#### 5.4.2.2 함수의 캡슐화 (1/2)

전역변수를 활용한 예제
```javascript
var buffAr = ['I am ', '', '. I live in ', '', '. I\'m ', '', ' years old.',];

function getCompletedStr(name, city, age) {
    buffAr[1] = name;
    buffAr[3] = city;
    buffAr[5] = age;

    return buffAr.join('');
}

var str = getCompletedStr('zzoon', 'seoul', 16);
console.log(str);   // I am zzoon. I live in seoul. I'm 16 years old.
```
**전역변수를 사용함에 따른 문제점**
- 외부에 노출
- 다른 함수에서 접근가능
- 동일한 변수 생성으로 인한 예기치 못한 오류 발생 가능

---

#### 5.4.2.2 함수의 캡슐화 (2/2)
클로저를 활용한 예제

```javascript
var getCompletedStr = (function () {
    // 자유 변수
    var buffAr = ['I am ', '', '. I live in ', '', '. I\'m ', '', ' years old.',];

    return (function (name, city, age) {    // 클로저를 리턴
        buffAr[1] = name;
        buffAr[3] = city;
        buffAr[5] = age;

        return buffAr.join('');
    });
})();

var str = getCompletedStr('zzoon', 'seoul', 16);
console.log(str);   // I am zzoon. I live in seoul. I'm 16 years old.
```

---

#### 5.4.2.3 setTimeout()에 지정되는 함수의 사용자 정의

```javascript
function callLater(obj, a, b) {
    return (function () {   // 클로저를 리턴
        obj["sum"] = a + b;
        console.log(obj["sum"]);
    });
}

var sumObj = {
    sum : 0
}

var func = callLater(sumObj, 1, 2);
setTimeout(func, 500);	// 3 <- 500ms 뒤에 결과 출력
```

---

### 5.4.3 클로저를 활용할 때 주의사항
#### 5.4.3.1 클로저의 프로퍼티값이 쓰기 가능하므로 그 값이 여러번 호출로 항상 변할 수 있음에 유의해야 한다

```javascript
function  outerFunc(argNum) {
    var num = argNum;
    return function (x) {
        num += x;
        console.log('num: ' + num);
    }
}

var exam = outerFunc(40);
exam(5);    // num: 45
exam(-10);  // num: 35
```

---

#### 5.4.3.2 하나의 클로저가 여러 함수 객체의 스코프 체인에 들어가 있는 경우도 있다
```javascript
function func() {
    var x = 1;
    // 객체 안에 클로저를 담아서 리턴
    return {
        func1 : function () {
            console.log(++x);
        },
        func2 : function () {
            console.log(-x);
        }
    };
}

var exam = func();
exam.func1();   // 2
exam.func2();   // -2
```

---

#### 5.4.3.3 루프 안에서 클로저를 활용할 때는 주의하자

```javascript
function countSeconds(howMany) {
    for (var i = 1; i <= howMany; i++) {
        setTimeout(function () {    // 
            console.log(i);
        }, i * 1000);
    }
}

countSeconds(3);    // 4가 3번 출력
```
```
function countSeconds(howMany) {
    for(var i = 1; i <= howMany; i++) {
        (function (currentI) {
            setTimeout(function () {
                console.log(currentI);
            }, currentI * 1000);
        })(i);
    }
}

countSeconds(3);	// 1초마다 순차적으로 출력
```
