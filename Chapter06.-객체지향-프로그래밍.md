# 6. 객체지향 프로그래밍
Tony@kakao**bank**  
Kenny@kakao**bank**

---

## 6.1 클래스, 생성자 메서드
- 자바스크립트의 여러 특성을 통해 객체지향프로그래밍을 구현하는 방법을 알아본다.
- 객체지향의 특성
    * 클래스, 생성자, 메서드
    * 상속
    * 캡슐화

---

## 6.1.1 클래스 기반의 OOP vs 프로토타입 기반의 OOP(1)
- 클래스 기반의 OOP
    - `클래스`로 기본적인 객체의 형태와 기능을 정의
    - `생성자`로 객체 생성
    - 모든 객체는 클래스에 정의된 구조대로 생성되고, `런타임`에 변경되지 않음.
    - `정적 타입`의 언어
    - ex) Java, C++

---

## 6.1.2 클래스 기반의 OOP vs 프로토타입 기반의 OOP(2)
- 프로토타입 기반의 OOP
    - 객체의 자료구조, 메서드를 `런타임시 변경 가능`.
    - `동적 타입`의 언어.
    - `정확성`, `안정성`, `예측성`의 관점에서 `클래스기반 >> 프로토타입기반` 나은 결과를 보장.
    - 하지만, 객체를 런타임시 동적으로 변경할 수 있다는 장점이 있음
        - 이 특성이 자바스크립트를 `어렵게 느끼고, 디버깅 하기 어렵게` 만드는 특성으로 생각됨.
    - ex) Javascript

---

## 6.1.3 JS에서의 클래스, 생성자, 메서드
- Java, C++에서는 `클래스`로 객체를 선언 및 생성자를 구현.
- Javascript에서는 클래스, 생성자, 메서드 모두 `함수객체`로 구현

````javascript
/*
 * 클래스 기반 OOP
 */
// Person 생성자 함수 선언
function Person ( arg ) {
    this.name = arg;

    this.getName = function() {
        return this.name;
    };

    this.setName = function ( name ) {
        this.name = name;
    }
}

var me = new Person ( "kenny" );
console.log ( me.getName() );       // kenny

me.setName ( "zzoon" );
console.log ( me.getName() );       // zzoon
````

- 자바스크립트를 이용한 `클래스 기반` OOP의 기본적인 형태.
- Person() 함수가 `클래스`이자, `생성자` 역할을 수행.
- 위 코드의 문제점
    - 객체를 생성할때마다 `동일한 속성 (지역변수, 메서드)이 중복되어 메모리에 생성`됨.
    - 자원 낭비 초래.
    - 이를 해결하는 방법이 `프로토타입 기반` OOP

---

## 6.1.4 6.1.3 코드의 문제 해결 - 프로토타입 기반 OOP(1)
````javascript
/*
 * 프로토타입 기반 OOP
 */
// Person 생성자 함수 선언
function Person ( arg ) {
    this.name = arg;
}

// 프로토타입 객체에 메서드 구현
Person.prototype.getName = function () {
    return this.name;
};

Person.prototype.setName = function ( name ) {
    this.name = name;
};

var me = new Person ( "kenny" );
var you = new Person ( "tony" );
console.log ( me.getName() );       // kenny
console.log ( me.setName() );       // tony
````

- Person, me, you가 name의 속성을 따로 가짐.
- getName, setName은 `Person.prototype`객체의 메서드를 공유해서 사용.
    - me, you를 생성자 함수를 통한 객체 생성시, `Person.prototype` 객체를 `부모객체(__proto__)`로 가짐.
    - me, you에서 getName() 사용시, `프로토타입 체인`으로 부모의 메서드를 실행.
- 따라서, 자바스크립트에서는 메서드 사용시, `프로토타입 객체`에 정의한 뒤 new를 통해 생성된 객체에 접근하는 것이 좋음.

---

## 6.1.4 6.1.3 코드의 문제 해결 - 프로토타입 기반 OOP(2) - 더글라스 크락포트 패턴
````javascript
/*
 * 프로토타입 기반 OOP - 더글라스 크락포트 패턴
 */
// Function 객체에 메서드 할당 메서드를 정의
Function.prototype.method = function ( name, func ) {
    this.prototype[name] = func;
};

// Person 생성자
function Person ( arg ) {
    this.name = name;
}

Person.method ( "getName", function () {
    return this.name;
});

Person.method ( "setName", function ( name) {
    this.name = name;
});

var me = new Person ( "kenny" );
var you = new Person ( "tony" );
console.log ( me.getName() );       // kenny
console.log ( me.setName() );       // tony
````

- 더글라스 크락포트의 추천
    - `객체 생성시 생성자함수의 사용을 권고하지 않음`''`
    - 직접 호출과 new를 통한 생성시, this 바인딩이 틀려짐.

---

## 6.2 상속
1. `프로토타입`을 이용한 상속
2. `클래스` 기반의 상속

- 자바스크립트의 클래스기반의 상속을 지원하지 않음.
- 따라서, 자바스크립트에서 상속을 구현하려면,
    - `클래스 기반`의 전통적인 상속방법을 흉내내거나,
    - `프로토타입 체인`을 이용한 `프로토타입 기반의 상속`을 구현해야 함.

---

### 6.2.1 프로토타입을 이용한 상속
- 더글라스 크락포트가 제안한 패턴으로, `프로토타입 기반 상속의 모든 것`을 나타냄.
- 아래의 코드는 `ES5의 Object.create()` 함수로 제공됨.

````javascript
function create_object ( o ) {
    function F() {}
    F.prototype = o;
    return new F();
}
````

1. F()라는 빈 함수 선언
2. F()의 프로토타입 객체를 인자로 받은 객체로 변경
3. F()를 생성자 함수로 호출하여 새로운 객체 생성. 이 때 객체는 o를 부모객체로 가리킴.

---

### 6.2.1.1 create() - create_object() 예제
````javascript
// person 객체 선언
var person = {
    name : "kenny",
    getName : function () {
        return this.name;
    },
    setName : function ( name ) {
        this.name = name;
    }
};

// 프로토타입 기반 상속 구현 함수
function create_object ( o ) {
    function F() {}
    F.prototype = o;
    return new F();
}

var student = create_object ( person );

student.setName ( "tony" );
console.log ( student.getName() );      // tony
````

---

### 6.2.1.2 extend()
- `object()` : 객체 상속시 사용
- `extend()` : 자식 객체에서 부모의 메서드를 재정의 혹은 추가할 때 사용
    - 자바스크립트에서는 범용적으로 extend()라는 함수로 객체에 자신이 원하는 객체 혹은 함수를 추가시킴.

````javascript
jQuery.extend = jquery.fn.extend = function ( obj, props ) {
    if ( !props ) { props = obj; obj = this; }
    for ( var i in props ) { obj[i] = props[i]; }
    return obj;
}
````

- 파라미터의 개수에 따라,
    - 2개이면, props의 프로퍼티를 모두 obj객체에 추가
    - 1개이면, extend()를 호출한 객체에 첫번째 인자의 프로퍼티를 모두 추가
- `jquery.fn` : jquery.prototype 객체
- `obj[i] = props[i]` : `얕은복사(shallow copy)`, 객체 혹은 참조타입은 참조값만 복사된다.
    - 다른곳에서 props[i]의 내용이 바뀌면 obj[i]도 변경됨.
    - 따라서, 프로퍼티가 참조타입일 경우에는 `깊은복사(deep copy)`를 해야 함.

---

### 6.2.1.3 create() 예제에 extend() 기능 추가
````javascript
// person 객체 생성
var person = {
    name : "kenny",
    getName : function () {
        return this.name;
    },
    setName : function ( name ) {
        this.name = name;
    }
};

// create() 구현
function create_object ( o ) {
    function F() {}
    F.prototype = o;
    return new F();
}

// extend() 구현
function extend ( obj, props ) {
    if ( !props ) {
        props = obj;
        obj = this;
    }

    for ( var i in props ) {
        // 얕은복사
        obj[i] = props[i];
    }

    return obj;
}

var student = create_object ( person );
var add = {
    setAge : function ( age ) {
        this.age = age;
    },
    getAge : function () {
        return this.age;
    }
};

extend ( student, add );

student.setAge ( 32 );
console.log ( student.getAge() );   // 32
console.dir ( student );            // F()
````

---

### 6.2.1.4 extend()의 깊은 복사 구현

---

### 6.2.2 클래스 기반의 상속
- `생성자함수`와 `프로토타입 객체` 통해 상속 구현
- 프로토타입 기반의 상속 : `객체 리터럴`, `create()` 함수를 통해 구현

````javascript
// Person 생성자함수 선언
function Person ( name ) {
    this.name = name;
}

// Person 프로토타입 객체에 메서드 추가
Person.prototype.getName = function () {
    return this.name;
}

Person.prototype.setName = function ( name ) {
    this.name = name;
}

// Student 생성자 함수 선언
function Student ( arg ) {
    // Person의 생성자 함수를 호출
    // Person.apply ( this, arguments );
}

var you = new Person ( "tony" );

// Student의 프로토타입 객체를 Person 생성자 함수로 생성된 객체로 지정
Student.prototype = you;

Student.prototype.setAge = function ( age ) {
    this.age = age;
};

var me = new Student ( "kenny" );

console.dir ( you );
console.dir ( me );                 // Student() --> Person()
console.log ( me.getName() );       // tony : Person의 name 프로퍼티
me.setName ( "kenny" );
console.log ( me.getName() );       // kenny : Student의 name 프로퍼티
````

---

### 6.2.2.1 부모객체와 독립적인 자식객체 만들기
- 6.2.1.1의 예제코드에서는 `Student.prototype`이 부모인 `Person.prototype`에 직접 접근함.
- 이는, `자식클래스의 메서드를 추가할때 문제`가 될 수 있음.
- 따라서, 부모클래스와 자식클래스를 독립적으로 나눌 수 있어야 함.

````javascript
// Person 생성자함수 선언
function Person ( name ) {
    this.name = name;
}

// Person 프로토타입 객체에 메서드 추가
Person.prototype.getName = function () {
    return this.name;
}

Person.prototype.setName = function ( name ) {
    this.name = name;
}

// Student 생성자 함수 선언
function Student ( arg ) {
}


// Student()와 Person() 사이에 더미 F()를 두어, 두 클래스를 분리시킴.
function F() {};
F.prototype = Person.prototype;
var f = new F();
Student.prototype = f;
Student.prototype.constructor = Student;
Student.super = Person.prototype;

console.dir ( f );                  // f() : Person으로 표시됨
console.dir ( Student.prototype );  // f() : Person으로 표시됨
console.dir ( Person.prototype );   // Object()

Student.prototype.setAge = function ( age ) {
    this.age = age;
};

var you = new Person ( "tony" );
console.log ( you );
me.setAge ( 21 );

var me = new Student ( "kenny" );
console.dir ( me );                 // Student() --> Person()
console.log ( me.getName() );       // undefined : Person의 this에 바인딩되는 것은 Student에서 접근 불가
me.setName ( "kenny" );
console.log ( me.getName() );       // kenny
````

---

### 6.2.2.2 조금 더 효율적인 상속함수
- 6.2.2.1의 예제코드도 `F()가 매번 상속시 새롭게 만들어지는 자원낭비` 문제가 발생.
- `Javascript Pattern`에서는 다음과 같은 함수를 소개.

````javascript
var inherit = function ( Parent, Child ) {
    var F = function() {};
    return function ( Parent, Child ) {
        F.prototype = Parent.prototype;
        Child.prototype = new F();
        Child.prototype.constructor = Child;
        Child.super = Parent.prototype;
    };
}();
````

- return의 function은 클로저 / `F는 가비지 콜렉션 대상에서 제외`
- F의 생성은 단 한번만 이뤄지고, inherit()이 반복 호출되어도 F는 중복생성 되지 않음.

---

## 6.3 캡슐화 (1/3)

-  캡슐화: 기본적으로 관련된 여러 가지 정보를 하나의 틀 안에 담는 것
-  정보 은닉 `Information hiding`의 개념
	- C++나 Java에서는 `public`, `private` 멤버를 선언함으로써 해당 정보를 외부로 노출시킬지 결정

```javascript
var Person = function (arg) {
    var name = arg ? arg : "zzoon"; // 외부에서 접근 불가능(private)
    this.getName = function () {    // 클로저 역할
        return name;
    }
    this.setName = function (arg) { // 클로저 역할
        name = arg;
    }
};

var me = new Person();
console.log(me.getName());  // zzoon
me.setName("tony");
console.log(me.getName());  // tony
console.log(me.name);       // undefined
```

---

## 6.3 캡슐화 (2/3)

```javascript
var Person = function (arg) {
    var name = arg ? arg : "zzoon";

    return {    // 객체로 리턴
        getName: function () {
            return name;
        },
        setName: function (arg) {
            name = arg;
        }
    };
};

var me = Person(); // or var me = new Person();
console.log(me.getName());  // zzoon
```

- 모듈 패턴: 메서드가 담겨있는 객체를 반환하는 함수
- `Person`함수 객체의 프로토타입에는 접근할 수 없음
- `Person`을 부모로 하는 프로토타입을 이용한 상속을 구현하기 용이하지 않다는 의미

---

## 6.3 캡슐화 (3/3)

```javascript
var Person = function (arg) {
    var name = arg ? arg : "zzoon"; // 자유변수

    var Func = function () {}
    Func.prototype = {
        getName: function () {
            return name;
        },
        setName: function (arg) {
            name = arg;
        }
    };

    return Func;    // 클로저
}();

var me = new Person();
console.log(me.getName());  // zzoon
```
- 객체를 반환하는 대신 함수를 반환함

---

## 6.4 객체지향 프로그래밍 응용 예제
### 6.4.1 클래스의 기능을 가진 `subClass`함수

- 함수의 프로토타입 체인
- `extend` 함수
- 인스턴스를 생성할 때 생성자 호출(여기서는 생성자를 `_init` 함수로 정한다)

---

#### 6.4.1.1 `subClass` 함수 구조

```javascript
var SuperClass = subClass(obj);
var SubClass = SuperClass.subClass(obj); // SuperClass를 상속받는 subClass
```

- 함수 `subClass`의 구조

```javascript
function subClass(obj) {
  // (1) 자식 클래스 (함수 객체) 생성
  // (2) 생성자 호출
  // (3) 프로토타입 체인을 활용한 상속 구현
  // (4) obj를 통해 들어온 변수 및 메서드를 자식 클래스에 추가
  // (5) 자식 함수 객체 반환
}
```

---

#### 6.4.1.2 자식 클래스 생성 및 상속

```javascript
function subClass(obj) {
    .......

    var parent = this;
    var F = function () {};

    var child = function () {};

    // 프로토타입 체이닝
    F.prototype = parent.prototype;
    child.prototype = new F();
    child.prototype.constructor = child;
    child.parent = parent.prototype;
    child.parent.constructor = parent;

    .......
    return child;
}
```

---

#### 6.4.1.3 자식 클래스 확장

```javascript
for (var i in obj) {
    if(obj.hasOwnProperty(i)) {
        child.prototype[i] = obj[i];
    }
}
```

---

#### 6.4.1.4 생성자 호출
```javascript
var child = function () {
    if(parent.hasOwnProperty("_init")){
        parent._init.apply(this, arguments);
    }
    if(child.prototype.hasOwnProperty("_init")) {
        child.prototype._init.apply(this, arguments);
    }
};
```

- 자식을 또다른 함수가 다시 상속받을 경우 `SuperClass` 생성자가 호출되지 않음
- 부모 클래서의 생성자를 호출하는 코드는 재귀적으로 구현할 필요가 있음

---

#### 6.4.1.5 `subClass` 보완 (1/2)

- 최상위 클래스

```javascript
var parent = this === window ? Function : this; // Node.js에서는 global
```


- 자식 클래스 역할을 하는 함수는 `subClass`함수가 있어야 함

```javascript
child.subClass = arguments.callee;
```

---

#### 6.4.1.5 `subClass` 보완 (2/2)
```javascript
function subClass(obj) {
    var parent = this === window ? Function : this;
    var F = function () {};

    var child = function () {
        var _parent = child.parent;

        if(_parent && _parent !== Function) {
            _parent.apply(this, arguments);
        }

        if(child.prototype._init) {
            child.prototype._init.apply(this, arguments);
        }
    };
```

---

```
    F.prototype = parent.prototype;
    child.prototype = new F();
    child.prototype.constructor = child;
    child.parent = parent;
    child.subClass = arguments.callee;

    for(var i in obj) {
        if(obj.hasOwnProperty(i)) {
            child.prototype[i] = obj[i];
        }
    }

    return child;
}
```

---

#### 6.4.1.6 `subClass` 활용

- 생성자 함수가 호출되는가?
- 부모의 메서드가 자식 인스턴스에서 호출되는가?
- 자식 클래스가 확장 가능한가?
- 최상위 클래스인 `Person`은 `Function`을 상속받는가?

#### 6.4.1..7 `subClass` 함수에 클로저 적용

```javascript
var subClass = function() {
    var F = function(){};
    
    var subClass = function(obj) {
        .......
    }
    return subClass;
}();
```

---

### 6.4.2 `subClass` 함수와 모듈 패턴을 이용한 객체지향 프로그래밍
```javascript
var person = function (arg) {
    var name = undefined;

    return {    // name의 정보를 캡슐화 시킨 객체를 리턴
        _init : function (arg) {
            name = arg ? arg : "zzoon";
        }
        getName: function () {
            return name;
        },
        setName: function (arg) {
            name = arg;
        }
    };
};

Person = subClass(person);
var iamhjoo = new Person("iamhjoo");
console.log(iamhjoo.getName());

Student = Person.subClass();
var student = new Student("student");
console.log(student.getName());
```

