## 園児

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

## カード

### 単一のカード情報の取得
```
GET /api/cards/:id
```

レスポンスボディ
```json
{
  "_id": "asdffdsa01234567",
  "owner": "鈴木信長",
  "children": ["563c18760aadbd54221b46d9"]
}
```

### 全てのカード情報の取得
ページングのためのパラメータが必要かも。
```
GET /api/cards
```

レスポンスボディ
```json
[{
  "_id": "asdffdsa01234567",
  "owner": "鈴木信長",
  "children": ["563c18760aadbd54221b46d9"]
}]
```
### カードの登録
```
POST /api/cards
```

リクエストボディ
```json
{
  "_id": "asdffdsa01234567",
  "owner": "鈴木信長",
  "children": ["563c18760aadbd54221b46d9"]
}
```

### カードの更新
```
PUT /api/cards/:id
```

リクエストボディ
```json
{
  "owner": "鈴木信長",
  "children": ["563c18760aadbd54221b46d9"]
}
```

### カードの削除
```
DELETE /api/cards/:id
```