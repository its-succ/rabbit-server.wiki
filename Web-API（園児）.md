## モデル
### 園児
|property|description|
|---|---|
|_id|園児のID（自動発行）|
|name|園児の氏名|
|birthday|園児の生年月日|
|sex|園児の性別（`"M"`または`"F"`）|
|cards|園児に関連づけられた[カード](../Web-API（カード）#モデル)の配列|

## API
### 全件取得

```
GET /api/children
```

レスポンスボディ
```json
[{
  "_id": "563c18760aadbd54221b46d9",
  "name" : "鈴木一郎",
  "birthday" : "2013-04-01",
  "sex" : "M"
}]
```

### １件取得
```
GET /api/children/{id}
```

レスポンスボディ
```json
{
  "_id": "563c18760aadbd54221b46d9",
  "name" : "鈴木一郎",
  "birthday" : "2013-04-01",
  "sex" : "M",
  "cards" : [{
    "_id": "asdffdsa01234567",
    "owner": "鈴木信長",
    "children": ["563c18760aadbd54221b46d9"]
  }]
}
```

### 登録
```
POST /api/children
```

リクエストボディ
```json
{
  "name" : "鈴木一郎",
  "birthday" : "2013-04-01",
  "sex" : "M"
}
```

### 更新
```
PUT /api/children/{id}
```

リクエストボディ
```json
{
  "name" : "鈴木一郎",
  "birthday" : "2013-04-01",
  "sex" : "M"
}
```

### 削除
```
DELETE /api/children/{id}
```
