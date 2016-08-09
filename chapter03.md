#  3 자바스크립트 데이터 타입과 연산자
Tony@kakao**bank**

---

# 3.5.1 배열 리터럴
- `[]`대괄호 사용
- 각 요소의 값만을 포함
- 배열 내 위치 인덱스 값을 넣어서 접근 (0부터 시작)

```javascript
var colorArr = ['orange', 'yellow', 'blue', 'green', 'red'];

console.log(colorArr[0]);
console.log(colorArr[1]);
console.log(colorArr[4]);
```

---

# 3.5.2 배열의 요소 생성

```javascript
var emptyArr = [];
console.log(emptyArr[0]);


emptyArr[0] = 100;
emptyArr[1] = undefined;
emptyArr[3] = 'eight';
emptyArr[7] = true;

console.log(emptyArr);
console.log(emptyArr.length);


var arr;
for( arr in emptyArr) {
    console.log(emptyArr[arr]);
}
```

---

# 3.5.3 배열의 length 프로퍼티
- 배열 내에 가장 큰 인덱스에 1을 더한 값
- 실제 메모리는 length 크기처럼 할당되지는 않음

```
var arr = [0, 1, 2];
console.log(arr.length);


arr.length = 5;
console.log(arr);


arr.length = 2;
console.log(arr);
console.log(arr[2]);
```

---

# 3.5.3.1 배열 표준 메서드와 length 프로퍼티
- `push()`: 배열의 현재 length 값의 위치에 새로운 원소값을 추가
```
var arr = ['zero', 'one', 'two'];

arr.push('three');
console.log(arr);

arr.length = 5;
arr.push('four');
console.log(arr);
```