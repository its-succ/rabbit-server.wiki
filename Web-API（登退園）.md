## モデル

### 登園・退園
|property|description|
|---|---|
|child|園児のID|
|card|カードのID|
|date|日付|
|time|日時|

### 登退園情報
|property|description|
|---|---|
|_id|登退園のID|
|child|園児のID|
|date|日付|
|enter.card|登園登録したカードのID|
|enter.time|登園日時|
|leave.card|退園登録したカードのID|
|leave.time|退園日時|

## API
### 登退園を記録する
#### 登園
```
POST /api/records/enter
```

#### 退園
```
POST /api/records/leave
```

#### リクエストボディ
```json
{
  "child": "563c18760aadbd54221b46d9",
  "card": "asdffdsa01234567",
  "date": "2016-05-31",
  "time": "2016-05-31 08:12:34"
}
```

- `time`省略時はサーバ側の現在日時を使用

### 登退園情報取得
```
GET /api/records/{id}{?month=2016-05,date=2016-05-31,child=563c18760aadbd54221b46d9}
```

- `month` 対象の月を"yyyy-MM"で指定する（`date`指定時は本パラメータは無効）
- `date` 対象の日を"yyyy-MM-dd"で指定する
- `child` 対象の園児のIDを指定する
- `id`指定時は他パラメータは無効

#### レスポンスボディ
```json
[{
  "_id": "56f4a7d8c62613eb24ae3c28",
  "child": "563c18760aadbd54221b46d9",
  "date": "2016-05-31",
  "enter": {
    "card": "asdffdsa01234567",
    "time": "2016-05-31 08:12:34"
  },
  "leave": {
    "card": "asdffdsa01234567",
    "time": "2016-05-31 16:23:45"
  }
}]
```

### 登退園情報を更新する
```
PUT /api/records/{id}
```

#### リクエストボディ
```json
{
  "child": "563c18760aadbd54221b46d9",
  "date": "2016-05-31",
  "enter": {
    "card": "asdffdsa01234567",
    "time": "2016-05-31 08:12:34"
  },
  "leave": {
    "card": "asdffdsa01234567",
    "time": "2016-05-31 16:23:45"
  }
}
```

### 登退園情報を削除する
```
DELETE /api/records/{id}
```
