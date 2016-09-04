# 6 객체지향 프로그래밍
Tony@kakao**bank**
Kenny@kakao**bank**

---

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