# Paper
- 論文情報に関する情報を提供するエンドポイント
- GET以外のリクエストにはGoogleアカウントによるOAuth認証が必要。
  - APIとUIを起動して`http://localhost:8080/oauth2/authorize/google`にアクセスすることで認証できる

## Search
指定した条件で論文を検索して返す

### route
GET `/api/v1/papers`

### params
- リクエストパラメータに以下を含めると条件に沿った論文を検索できる
- 日本語の場合はURLエンコードして渡す

```
'year': 論文掲載年(int)
'task': 論文のタスク、タスクの定義は曖昧なので一考の余地あり(string)
'title': 論文のタイトルに含まれる文字列。この文字列を含むタイトルの論文を返す(string),
'introduction': 論文のintroduction(日本語論文) or abstruct(英語論文)に含まれる文字列を指定し、その文字列を含む論文を返す(string)
'lang': string (japanese or english),
'conference': 会議名(string)
'author': 著者名(string)
```

### response
- 200
```
[
    {
        "id": *,
        "year": 20**,
        "task": "***",
        "title": "***",
        "url": "https://***",
        "introduction": "~~~",
        "lang": "***",
        "conference": "***"
    },
    {
         "id": ...
    }, ...
]
```

## Find
指定したIDの論文情報を返す

### route
GET `/api/v1/papers/:id` （:idは整数）

### params
```
なし
```

### response
- 200
```

{
    "id": *,
    "year": 20**,
    "task": "***",
    "title": "***",
    "url": "https://***",
    "introduction": "~~~",
    "lang": "***",
    "conference": "***"
}
```

## Find by author id
指定した著者IDの論文リストを取得する

### route
GET `/api/v1/papers/author/:id`(:idは著者ID)

### params
```
なし
```

### response
- 200
```
[
    {
        "id": *,
        "year": 20**,
        "task": "***",
        "title": "***",
        "url": "https://***",
        "introduction": "~~~",
        "lang": "***",
        "conference": "***"
    },
    {
         "id": ...
    }, ...
]
```
 

# Add
論文情報を追加

## route
POST `/api/v1/papers`

## params
```
{
    'year': int,
    'label': string
    'task': string,
    'title': string(required),
    'introduction': string,
    'lang': string (japanese or english),
    'conference': string,
    'author': List<string>
}
```

## response
- 200（成功時）
```
```

# Set
論文情報を更新

## route
PATCH `/api/v1/papers/:id`(:idは論文ID)

## params
```
{
    'year': int,
    'label': string
    'task': string,
    'title': string(required),
    'introduction': string,
    'lang': string (japanese or english),
    'conference': string,
    'author': List<string>
}
```

## response
- 200（成功時）
```
```

# Delete
論文情報を削除

## route
DELETE `/:id`(:idは論文ID)

## params
```
なし
```

## response
- 200（成功時）
```
なし
```