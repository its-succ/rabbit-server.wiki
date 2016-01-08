## 園児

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

## カード

### 全件取得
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

### １件取得
```
GET /api/cards/{id}
```

レスポンスボディ
```json
{
  "_id": "asdffdsa01234567",
  "owner": "鈴木信長",
  "children": ["563c18760aadbd54221b46d9"]
}
```

### 登録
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

### 更新
```
PUT /api/cards/{id}
```

リクエストボディ
```json
{
  "owner": "鈴木信長",
  "children": ["563c18760aadbd54221b46d9"]
}
```

### 削除
```
DELETE /api/cards/{id}
```