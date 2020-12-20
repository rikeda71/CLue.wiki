# 関連リンク

- [API Document](https://github.com/s14t284/CLue/wiki/API-Documentation-(in-Japanese))
- [UI Component List](https://s14t284.github.io/CLue)

# 動作方法

## APIの起動方法

1. [gist](https://gist.github.com/s14t284/165fb4865a023fcf92519f6493d3fb6c)からデータをダウンロードして解答しておく

2. 以下のコマンドを実行

```bash
$ docker-compose up -d
```

3. 以下のコマンドを実行

```bash
$ python3 utils/insert_tsv_to_db.py -d ダウンロードしたデータのディレクトリ -s nlp -l japanese  # データをMySQLに投入する
```

4. 以下のコマンドでAPIを叩けるか確認

```bash
$ curl http://localhost:8080/api/v1/papers/1
{"paperId":~~,"year":~~,"label":~~,"task":~~,"session":~~,"title":~~,
"url":https://www.anlp.jp/proceedings/annual_meeting/~~", "introduction":"~~", .... 
}
```

## UIの起動方法

1. 以下のコマンドを実行（そのうち、docker-composeでAPIと同時に起動するようにしたい）

```bash
$ cd frontend
$ npm ci
$ npm start  # APIを起動してから
```