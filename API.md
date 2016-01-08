## カード

### 単一のカード情報の取得
```
GET /api/card/:id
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
GET /api/card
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
POST /api/card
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
PUT /api/card/:id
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
DELETE /api/card/:id
```