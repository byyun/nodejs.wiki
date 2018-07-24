> semantic url
```
http://a.com/topic/path
```

```
/topic/:id

req.params.id ==> :id를 받기 위해
```
```
app.get('/topic/:id/:mode', function(req, res) {
  //res.send(req.params.id+','+req.params.mode)
  if(req.params.mode == 'new') {
    res.send('Hello new');
  } else {
    res.send('Hello');
  }
})
```