Welcome to the rabbit-server wiki!

Web API

取得
```
GET http://localhost:3000/api/children/{id}
```

作成
```
POST http://localhost:3000/api/children

{
  "name" : "鈴木一郎",
  "birthday" : "2013-04-01",
  "sex" : "M"
}
```

更新
```
PUT http://localhost:3000/api/children/{id}

{
  "name" : "鈴木一郎",
  "birthday" : "2013-04-01",
  "sex" : "M"
}
```

削除
```
DELETE http://localhost:3000/api/children/{id}
```