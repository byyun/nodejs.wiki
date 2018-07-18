>참고
```
http://expressjs.com/ko/guide/using-template-engines.html
```
>설치
```
npm install jade --save  or npm install pug --save 

express에 세팅
app.set('view engine', 'jade'); //사용할 템플릿 엔진을 Express에게 알리는 명령.
app.set('views', './views') // jade 를 사용할 템플릿 디렉토리를 지정 해주어야함.
```
```
html
 head
  title Hello world
 body
  h1 Hello Template & Jade
  ul
    - for(var i=0; i<5; i++)
    li coding
  div= time
```
```
var lis = '';
  for(var i=0; i < 5; i++) {
    lis = lis + '<li>coding</li>';
  }
  var time = Date();
  var output = `<!DOCTYPE html>
  <html>
    <head>
      <meta charset="utf-8">
      <title></title>
    </head>
    <body>
      Hello, Dynamic!
      <ul>
      ${lis}
      </ul>
      ${time}
    </body>
  </html>`;
  res.send(output);
```