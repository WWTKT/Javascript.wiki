
#  3 자바스크립트 데이터 타입과 연산자
Tony@kakao**bank**  
Kenny@kakao**bank**  


---

## 3.1 자바스크립트 기본 타입
- 기본타입 : Number, String, Boolean, Null, Undefined


### 3.1.1 숫자
1. 모든 숫자를 `64비트 부동소수점` 형태로 저장
2. 정수와 소수를 나누지 않으므로, 나눗셈연산시 주의필요
````javascript
var intNum      = 10;
var floatNum    = 0.1;

// 2번
var divied = 5 / 2;    
console.log ( divied );               // 2.5
console.log ( Math.floor(divied) );   // 2
````
[소스보기](https://github.com/WWTKT/Javascript/blob/master/Chapter3/js/01.Default-Type.js)

---

### 3.1.2 String
1. `'` 와 `''` 모두 사용 가능
2. 한번 정의된 문자열은 변하지 않음 : 길이가 1인 문자열만 해당
````javascript
var singleQuoteStr  = 'single quote string';
var doubleQuoteStr  = "double quote string";
var singleChar      = 'a';

// 2번
var str = 'test';
console.log ( str[0], str[1], str[2], str[3]);  // t e s t
str[0] = 'T';
console.log ( str );  // test --> 길이가 1인 문자열만 해당
str = 'TEST';
console.log ( str );  // TEST
````
[소스보기](https://github.com/WWTKT/Javascript/blob/master/Chapter3/js/01.Default-Type.js)

---

### 3.1.3 Boolean
* true 혹은 false를 나타냄
````javascript
var boolVar = true;
````

---

### 3.1.4 Null 과 Undefined
1. 둘 다 모두 값이 비어있음을 의미.
2. 디폴트 값은 undefined
3. undefined는 `타입`이자 `값`을 나타냄
4. undefined는 선언만되고 값이 할당되지 않은 상태
5. null은 선언 후 값이 null로 할당된 상태 ( null의 타입은 Object )
````javascript
var nullVar = null;

// 5번
console.log ( typeof nullVar === null );  // false
console.log ( nullVar === null );         // true


// 콘솔로그 출력
console.log( typeof intNum    // Number
    , typeof floatNum         // Number
    , typeof singleQuoteStr   // String
    , typeof doubleQuoteStr   // String
    , typeof singleChar       // String
    , typeof boolVar          // Boolean
    , typeof emptyVar         // undefined
    , typeof nullVar );       // Object
````
[소스보기](https://github.com/WWTKT/Javascript/blob/master/Chapter3/js/01.Default-Type.js)

---

## 3.2 자바스크립트 참조 타입 ( 객체 타입 )
- 기본타입을 제외한 모든 타입은 `객체` ( 참조타입 == 객체 ).
- 객체는 `'key : value'`의 프로퍼티를 담는 컨테이너.
- 객체의 프로퍼티는 기본타입과 객체 모두를 담을 수 있음.
- 함수를 가리키는 객체의 프로퍼티는 `메서드`라 함.

---

### 3.2.1 객체의 생성
- 클래스의 개념 없음
1. 기본 Object() 생성자 함수 사용.
2. 객체 리터럴 사용.
3. 생성자함수를 사용.
````javascript
// 1번
var foo1 = new Object();

foo1.name    = 'kenny';
foo1.age     = 32;
foo1.gender  = 'male';

console.log ( typeof foo1 );  // Object
console.log ( foo1 );         // Object


// 2번
var foo2 = {
      name      : 'kenny'
    , age       : 32
    , gender    : 'male'
};

console.log ( typeof foo2 );  // Object
console.log ( foo2 );         // Object


// 3번 : Chapter4 에서 다룸
````
[소스보기](https://github.com/WWTKT/Javascript/blob/master/Chapter3/js/02.Reference-Type.js)

---

### 3.2.2 객체의 프로퍼티
- 접근 표기법 : `대괄호` / `.`
- 읽기, 갱신, 동적생성 가능
````javascript
/* 객체 리터럴 생성 */
console.log ( "__KENNY__ 객채 리터럴 생성");
var foo1 = {
      name  : 'kenny'
    , major : 'electronic engineering'
}

/* 프로퍼티 읽기 */
console.log ( "__KENNY__ 프로퍼티 읽기");
console.log ( foo1.name );      // kenny
console.log ( foo1['name'] );   // kenny
console.log ( foo1.nickname );  // undefined


/* 프로퍼티 갱신 */
console.log ( "__KENNY__ 프로퍼티 갱신");
foo1.major = 'computer science';
console.log ( foo1.major );     // computer science
console.log ( foo1['major']);   // computer science


/* 프로퍼티 동적생성 */
console.log ( "__KENNY__ 프로퍼티 동적생성");
foo1.age = 32;
console.log ( foo1.age );       // 32
console.log ( foo1 );           // Object 

````
[소스보기](https://github.com/WWTKT/Javascript/blob/master/Chapter3/js/03.Object-Property.js)

---

### 3.3.3 대괄호 표기법
- 반드시 사용해야 하는 경우 : 프로퍼티명이 `표현식`이거나 `예약어`인 경우
- 주의사항
    1. 문자열형태('')로 접근해야 함
    2. 그렇지 않으면, 내부적으로 toString() 메서드를 통해 올바르지 않은 값으로 접근됨
````javascript
foo1['full-name'] = 'kenny.k';
console.log ( foo1['full-name'] );    // kenny.k
// console.log ( foo1[full-name] );
console.log ( foo1.full-name );       // NaN
console.log ( foo1.full );            // undefined


// 모든 프로퍼티 출력
console.log ( "__KENNY__ 모든 프로퍼티 출력");
var prop;
for ( prop in foo1 ) {
    console.log ( prop, foo1[prop] ); // name Kenny ...
}


// 객체 프로퍼티 삭제
console.log ( "__KENNY__ 객체 프로퍼티 삭제");
console.log ( foo1.age );             // 32
delete foo1.age; 
console.log ( foo1.age );             // undefined
````
[소스보기](https://github.com/WWTKT/Javascript/blob/master/Chapter3/js/03.Object-Property.js)

---

## 3.3 참조 타입의 특성
- 모든 연산이 실제값이 아닌 `참조값`으로 처리됨.
- 변수가 담고 있는 값은 실제값이 아니라, 참조값임.

---

### 3.3.1 참조 변수
- 변수 `objA`는 리터럴로 생성된 객체를 가리키는 참조값을 저장한다.
- `objA 객체`는 `참조변수 objA`가 가리키고 있는 객체 ( 편의상 객체의 이름을 참조변수의 이름으로 사용한 의미임 )
````javascript
console.log ( "__KENNY__ 참조변수");
var objA = {
    val : 40
};
var objB = objA;

console.log ( objA.val, objB.val );    // 40 40

objB.val = 50;
// objA와 objB는 같은 값을 참조하고 있음
console.log ( objA.val, objB.val );    // 50 50
````
[소스보기](https://github.com/WWTKT/Javascript/blob/master/Chapter3/js/04.Reference-Type-Specification.js)

---

### 3.3.2 객체 비교
- 객체의 프로퍼티값을 비교하는 것이 아니라, 참조값을 비교함.
````javascript
console.log ( "__KENNY__ 객체 비교");
var a = 100;
var b = 100;

var objAA = { val : 100 };
var objBB = { val : 100 };
var objCC = objBB;

console.log ( a == b );           // true
console.log ( objAA == objBB );   // false
console.log ( objBB == objCC );   // true
console.log ( objAA === objBB );  // false
console.log ( objBB === objCC );  // true
````
[소스보기](https://github.com/WWTKT/Javascript/blob/master/Chapter3/js/04.Reference-Type-Specification.js)

---

### 3.3.3 Call by Reference
- 기본타입이 함수의 매개변수로 전달되었을때 : Call by Value 방식
- 참조타입이 함수의 매개변수로 전달되었을때 : Call by Reference 방식
````javascript
console.log ( "__KENNY__ Call by Reference");

var aaa = 100;
var objAAA = { val:100 };

function changeArgs ( aaa, objAAA ) {
    aaa = 200;
    objAAA.val = 200;
}

console.log ( aaa );          // 100
console.log ( objAAA );       // Object --> val = 100

changeArgs ( aaa, objAAA );   

console.log ( aaa );          // 100
console.log ( objAAA );       // Object --> val = 200
````
[소스보기](https://github.com/WWTKT/Javascript/blob/master/Chapter3/js/04.Reference-Type-Specification.js)

---

## 3.4 프로토타입
 - 자바스크립트의 모든 객체는, 자신의 `'부모' 역할을 하는 객체와 연결`되어 있다.
 - `부모의 프로퍼티를 자신의 것`처럼 사용할 수 있다.
 - 이 때, 부모객체를 `'프로토타입 객체(프로토타입)'` 라고 한다.
 - 모든 객체는 프로토타입 객체를 가리키는 `'__proto__'와 같은 숨겨진 프로퍼티`가 있다 ( ECMAScript 명세에서는 '[[Prototype]]' )
 - 모든 객체의 프로토타입은 자바스크립트의 `룰에 따라 객체 생성시 결정`된다 --> 프로토타입체이닝은 Chapter4에서..
 - 객체 리터럴 방식으로 생성된 객체의 프로토타입은 `Object.prototype`이 된다.
````javascript
var foo = {
      name  : 'kenny'
    , age   : 32
};

console.log ( foo.toString() );   // object --> toString() 메서드가 없지만 사용가능
console.dir ( foo );              // Object
````
[소스보기](https://github.com/WWTKT/Javascript/blob/master/Chapter3/js/05.Prototype.js)

---

## 3.5 배열
### 3.5.1 배열 리터럴
- `[]`대괄호 사용
- 각 요소의 값만을 포함
- 배열 내 위치 인덱스 값을 넣어서 접근 (0부터 시작)

```javascript
var colorArr = ['orange', 'yellow', 'blue', 'green', 'red'];

console.log(colorArr[0]);   // orange
console.log(colorArr[1]);   // yellow
console.log(colorArr[4]);   // red
```

---

### 3.5.2 배열의 요소 생성

```javascript
var emptyArr = [];
console.log(emptyArr[0]);   // undefined


emptyArr[0] = 100;
emptyArr[1] = undefined;
emptyArr[3] = 'eight';
emptyArr[7] = true;

console.log(emptyArr);      // Array[8]
console.log(emptyArr.length);   // 8


var arr;
for( arr in emptyArr) {
    console.log(emptyArr[arr]);
    // 100 -> undefined -> eight -> true
}
```

---

### 3.5.3 배열의 length 프로퍼티
- 배열 내에 가장 큰 인덱스에 1을 더한 값
- 실제 메모리는 length 크기처럼 할당되지는 않음

```javascript
var arr = [0, 1, 2];
console.log(arr.length);


arr.length = 5;
console.log(arr);


arr.length = 2;
console.log(arr);
console.log(arr[2]);
```

---

#### 3.5.3.1 배열 표준 메서드와 length 프로퍼티
- `push()`: 배열의 현재 length 값의 위치에 새로운 원소값을 추가
```javascript
var arr = ['zero', 'one', 'two'];

arr.push('three');
console.log(arr);

arr.length = 5;
arr.push('four');
console.log(arr);
```

---

### 3.5.4 배열과 객체 1/2
- 배열과 객체의 생성

```javascript
var colorsArray = ['orange', 'yellow', 'green'];
console.log(colorsArray[0]);
console.log(colorsArray[1]);
console.log(colorsArray[2]);

var colorsObj = {
    '0':'orange',
    '1':'yellow',
    '2':'green'
};
```

---

### 3.5.4 배열과 객체 2/2
- `typeof` 연산자 비교
- `length` 프로퍼티 존재 여부
- 배열 표준 메서드 호출 여부
```javascript
console.log(colorsObj[0]);
console.log(colorsObj[1]);
console.log(colorsObj[2]);

console.log(typeof colorsArray);
console.log(typeof colorsObj);

console.log(colorsArray.length);
console.log(colorsObj.length);

colorsArray.push('red');
colorsObj.push('red');
```

---

### 3.5.4 배열과 객체 > 프로토타입
- 객체와 배열의 프로토타입 비교

```javascript
var emptyArray = [];
var emptyObj = {};

console.dir(emptyArray.__proto__);
console.dir(emptyObj.__proto__);
```
_크롬에서만 확인 가능_

---

### 3.5.5 배열의 프로퍼티 동적 생성
- 배열도 자바스크립트 객체, 따라서 동적으로 프로퍼티 추가 가능
- 배열의 `length`프로퍼티는 가장 큰 인덱스가 변했을 경우에만 변경됨

```javascript
var arr = ['zero', 'one', 'two'];
console.log(arr.length);
arr.color = 'blue';

arr['name'] = 'number_array';
console.log(arr.length);

arr[3] = 'red';
console.log(arr.length);

console.dir(arr);
```

---

### 3.5.6 배열의 프로퍼티 열거
이전 페이지에서 연결

```javascript
for(var prop in arr) {
    console.log(prop, arr[prop]);
}

for(var i = 0 ; i < arr.length ; i++ ) {
    console.log(i, arr[i]);
}
```

---

### 3.5.7 배열 요소 삭제
- `delete`연산자

```javascript
var arr = ['zero', 'one', 'two', 'three'];
delete arr[2];

console.log(arr);
console.log(arr.length);

for(var prop in arr) {
    console.log(prop, arr[prop]);
}
```
- `splice()`메서드
```javascript
var arr = ['zero', 'one', 'two', 'three'];

arr.splice(2, 1);

console.log(arr);
console.log(arr.length);
```

---

### 3.5.8 Array() 생성자 함수
- 호출할 때 인자가 1개&숫자일 경우: 인자를 length로 갖는 빈배열 생성
- 그외의 경우: 호출된 인자를 요소로 갖는 배열 생성

```javascript
var foo = new Array(3);
console.log(foo);           // Array[3] length만 존재
console.log(foo.length);    // 출력값 3

var bar = new Array(1,2,3);
console.log(bar);           // [1, 2, 3] 원소를 가진 Array[3]
console.log(bar.length);    // 출력값 3
```

---

### 3.5.9 유사 배열 객체
- 유사 배열 객체: `length`프로퍼티를 가진 객체
- `apply()`메서드를 사용하면 표준 배열 메서드 활용 가능

```javascript
var arr = ['bar'];
var obj = {name: 'foo', length: 1};

arr.push('baz');
console.log(arr); // Array[2] -> ['bar', 'baz']

Array.prototype.push.apply(obj, ['baz']);
console.log(obj); // Object -> {1: 'baz', length:2, name:'foo'}
```

---

## 3.6 기본 타입과 표준 메서드
- 기본값은 메서드 처리 순간에 객체로 변환된 다음 표준메서드 호출
- 메서드 호출이 끝나면 다시 기본값으로 복귀

```javascript
var num = 0.5;
console.log(num.toExponential(1)); // 5.0e-1

console.log("test".charAt(2)); // s
```

---

## 3.7 연산자
### 3.7.1 + 연산자
- 더하기 연산
- 문자열 연결 연산

```javascript
var add1 = 1 + 2;
var add2 = 'my ' + 'string';
var add3 = 1 + 'string';
var add4 = 'string' + 2;

console.log(add1);  // 3
console.log(add2);  // my string
console.log(add3);  // 1string
console.log(add4);  // string2
```

---

### 3.7.2 typeof 연산자
- 피연산자의 타입을 문자열 형태로 리턴

 타입|피연산자 |결과
-------|-----|---------------
기본타입 | 숫자 | 'number'
기본타입 | 문자열 | 'string'
기본타입 | 불린값 | 'boolean'
기본타입 | null | 'object'
기본타입|undefined | 'undefined'
참조타입|객체|'object'
참조타입|배열|'object'
참조타입|함수|'function'


---

### 3.7.3 ==(동등) 연산자와 ===(일치) 연산자
- 두 값이 동일한지 확인
- ==(동등): 비교하려는 피연산자의 타입이 다를 경우에 타입 변환 후 비교
- ===(일치): 타입이 다를 경우에 타입 변경하지 않고 비교

```javascript
console.log( 1 == '1');     // true
console.log( 1 === '1');    // false
```

---

### 3.7.4 !! 연산자
- !!: 피연산자를 불린값으로 변환

```javascript
console.log(!!0);   // false
console.log(!!1);   // true
console.log(!!'string');    // true
console.log(!!'');          // false
console.log(!!true);        // true
console.log(!!false);       // false
console.log(!!null);        // false
console.log(!!undefined);   // false
console.log(!!{});          // true
console.log(!![1,2,3]);     // true
```
