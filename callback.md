```
a = [3,1,2];
console.log(a);
==> [3, 1 ,2]
a = [3,1,2]; a.sort(); console.log(a);
console.log(a);
==> [1, 2, 3]
a = [3,1,2]; funtion b(v1, v2){return v2-v1}; a.sort(b); console.log(a);
==> [3, 2, 1]
a = [3,1,2]; funtion b(v1, v2){return v1-v2}; a.sort(b); console.log(a);
==> [1, 2, 3] 
a = [3,1,2]; funtion b(v1, v2){return 0}; a.sort(b); console.log(a);
==> [3, 1, 2] 정렬이 되지 않음
a = [3,1,2]; funtion b(v1, v2){console.log('c', v1 ,v2); return 0}; a.sort(b); console.log(a);
c 3 1
c 1 2
[3, 1, 2]

sort라는 함수는 b라는 함수를 매개변수로 인자로 받으면 sort라는 함수는 내부적으로 필요할때마다
어떤값을 앞으로 보낼 건지, 뒤로 보낼건지 판단할 일이 있을때마다 b라는 함수를 호출하도록 되어있음.

sort라는 함수에 인자로 다른 함수를 전달했고, 전달된 함수를 "콜백 함수"라고 한다.
위에서 콜백함수를 정의 했지만, sort라는 함수가 내부적으로 필요할 때 호출되었음
콜백함수는 다른 함수에 의해 호출당할 함수.


콜백함수에 b라는 이름이 있는 이유는 나중에 여러번 호출할 일이 있을때 이름을 지어주지만,
정렬 순서를 위해 일회성으로 사용한다면, 인자 자리에 직접 익명으로 함수를 정의해준다.
a = [3,1,2]; a.sort(funtion(v1, v2){return v2-v1};); console.log(a);
콜백함수는 익명함수라고도 함.

==> function sort(callback){callback();}; 
    sort(function(){console.log('Hello Callback')};

    Hello Callback
```

> w3school.com 발췌
```
array.sort(compareFuncion - 인자값)

compareFunction - optional(선택사항-써도 되고 안써도 됨.)
써야한다면 funcion(a, b){return a-b} 형식을 써야한다
```