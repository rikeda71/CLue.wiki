# 関連リンク

- [API Document](https://github.com/s14t284/CLue/wiki/API-Endpoint)
- [UI Component List](https://s14t284.github.io/CLue)

# 動作方法

## 起動方法

1. [gist](https://gist.github.com/s14t284/165fb4865a023fcf92519f6493d3fb6c)からデータをダウンロードして解凍しておく

1. `.env.sample` を `.env` にコピーし、内容を埋める 
    ```
    DB_USER=
    DB_PASSWORD=
    DB_ROOT_USER=
    DB_ROOT_PASSWORD=
    AUTH_USER=
    AUTH_PASSWORD=
    TZ=Asia/Tokyo
    GOOGLE_CLIENT_ID=
    GOOGLE_CLIENT_SECRET=
    ```

1. 以下のコマンドを実行

    ```bash
    $ cd frontend
    $ npm ci
    $ cd ../
    $ docker-compose up -d
    ```

1. 以下のコマンドを実行

    ```bash
    $ python3 -m venv .venv
    $ source .venv/bin/activate
    $ pip install -r requirements.txt
    $ python3 utils/insert_tsv_to_db.py -d ダウンロードしたデータのディレクトリ -s nlp -l japanese  # データをMySQLに投入する
    ```

1. 以下のコマンドでAPIを叩けるか確認

    ```bash
    $ curl http://localhost:8080/api/v1/papers/1
    {"paperId":~~,"year":~~,"label":~~,"task":~~,"session":~~,"title":~~,
    "url":https://www.anlp.jp/proceedings/annual_meeting/~~", "introduction":"~~", .... 
    }
    ```

1. ブラウザから `localhost:3000` にアクセスしてページを開く