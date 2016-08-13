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