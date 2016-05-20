## モデル
### カード
|property|description|
|---|---|
|_id|カードのID|
|owner|カード所有者の氏名|
|children|カードと関連付けられた園児のIDの配列|

## API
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