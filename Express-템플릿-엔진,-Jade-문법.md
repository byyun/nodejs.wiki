>참고
```
http://expressjs.com/ko/guide/using-template-engines.html
http://jade-lang.com/
```
>설치
```
npm install jade --save  or npm install pug --save 

express에 세팅
app.set('view engine', 'jade'); //사용할 템플릿 엔진을 Express에게 알리는 명령. jade라는 확장 파일을 세팅
app.set('views', './views') // jade 를 사용할 views 템플릿 디렉토리를 지정 해주어야함.
app.locals.pretty = true; // jade 문법은 들여쓰기에 의해 코드가 작성되는데 그것을 자동으로 이쁘게 만들어주도록 세팅
app.get('/template', function(req, res) {
  res.render('temp', {time:Date(), _title:'Jade'}); //템플릿엔진을 사용하는 템플릿 소스를 읽어옴(렌더링), temp파일을 웹페이지로 렌더링해서 전송한다는 뜻
  //temp라는 템플릿을 호출해서 렌더링한 결과를 사용자에게 response 한다.
  //temp.jade안에서 사용할 변수(time, _title)를 지정하여 렌더링한다.
})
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
***
>jade
```
jade 에서 javascript의 문법 (ex: for문) 을 쓰려면 jade 안에서 약속한 -(마이너스)를 앞에 붙혀줘야함
변수는 =(이퀄)을 붙혀줘야함. 변수는 jade 밖(jade를 사용하는 Express)에서 값을 주입시켜줘야함.
```