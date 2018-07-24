> 기본적으로 post로 전달된 데이터는 정의 되어있지 않다. 사용하려면 body-parser, multer 라는 미들웨어를 설치해야한다.
> 설치
```
npm install body-parser --save

var bodyParser = require('body-parser'); //body-parser 확장기능(미들웨어)
app.use(bodyParser.urlencoded({ extended: false})) //어플리케이션으로 들어오는 모든 요청들은 bodyParser라는 미들웨어를 먼저 통과한 후 route가 동작
```

```
var app = require('express')();
var bodyParser = require('body-parser');
var multer = require('multer'); // v1.0.5
var upload = multer(); // for parsing multipart/form-data

app.use(bodyParser.json()); // for parsing application/json
app.use(bodyParser.urlencoded({ extended: true })); // for parsing application/x-www-form-urlencoded

app.post('/profile', upload.array(), function (req, res, next) {
  console.log(req.body);
  res.json(req.body);
});
```