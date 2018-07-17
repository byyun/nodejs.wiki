>참고
```
**https://underscorejs.org/**
```

>설치
```
**npm install underscore**
undserscore 설치 후 extraneous (이물질, 외부의, 부가적인) 문구가 나온다면, 나의 패키지에 온전하게 포함 시키지 않았다는 뜻

온전하게 포함 시키려면
**npm install underscore --save**
underscore 를 package.json 에 의존(dependencies) 시킴.

일시적으로 사용할 경우에는 의존 시키지 않음. 
패키지에 꼭 필요하고 어느 상황이든 같이 써야한다면 포함(의존) 시킴.
```
