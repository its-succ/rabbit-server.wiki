## モデル

### 登園・退園
|property|description|
|---|---|
|child|園児のID|
|card|カードのID|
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
POST /api/record/enter
```

#### 退園
```
POST /api/record/leave
```

#### リクエストボディ
```json
{
  "child": "563c18760aadbd54221b46d9",
  "card": "asdffdsa01234567",
  "time": "2016-05-31 08:12:34"
}
```

`time`省略時はサーバ側の現在日時を使用

### 登退園情報取得
#### １ヶ月全園児
```
GET /api/records/{yyyymm}
```

#### １日全園児
```
GET /api/records/{yyyymmdd}
```

#### １ヶ月１園児
```
GET /api/records/{yyyymm}/{id}
```

#### １日１園児
```
GET /api/records/{yyyymmdd}/{id}
```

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
