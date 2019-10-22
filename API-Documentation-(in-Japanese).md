## Search
指定した条件で論文を検索

#### route
GET `/papers`

#### params
```
{
    'year': int,
    'task': string,
    'title': string,
    'introduction': string,
    'lang': string (japanese or english),
    'conference': string,
    'author': string
}
```

#### response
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

## Insert
論文情報を追加

#### route
POST `/papers`

#### params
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

#### response
- 200
```
```