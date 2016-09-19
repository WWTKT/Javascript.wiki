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
