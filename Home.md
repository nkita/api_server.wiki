# nginx + Python + PostgreSQLによるAPIサーバを構築する。

```
docker run -d --name pgs -e POSTGRES_PASSWORD=postgres -e PGDATA=/var/lib/postgresql/data/pgdata -v ~/docker/pgdata:/var/lib/postgresql/data/pgdata -p 5432:5432 postgres:9.6
create role app_user with login password 'app_user'
create database app_db owner app_user;
CREATE EXTENSION "uuid-ossp"; ※postgresユーザ、app_dbに接続後実行。
```
以下app_db
```
create table tb_json(
 id  uuid primary key,
 parent_id uuid,
 add_date timestamp without time zone,
 modify_date timestamp without time zone,
 data jsonb,
 type text
);

type d:
 {"title":"サンプルディレクトリ","memo":"このメモは・・・・・"}
 {"title":"01_マイピクチャ","memo":"このメモは・・・・・"}
 {"title":"02_マイドキュメント","memo":"このメモは・・・・・"}
 {"title":"02_02_サブドキュメント","memo":"このメモは・・・・・"}


type f:
 {"title":"サンプルファイル","ext":"pdf","filepath":"/***/***/***.pdf","memo":"このファイルは・・・・・"}
例）
select * from tb_json where data->>'name' LIKE '%'
```



## PostgreSQL
1. useradd {ユーザ名}
2. wget https://download.postgresql.org/pub/repos/yum/9.6/redhat/rhel-7-x86_64/pgdg-centos96-9.6-3.noarch.rpm
3. rpm -ivh pgdg-centos96-9.6-3.noarch.rpm
4. yum -y install postgresql96-server postgresql96-devel postgresql96-contrib
5. /usr/pgsql-9.6/bin/postgresql96-setup initdb
6. systemctl start postgresql-9.6
7. su - postgres
8. psql
9. create role {ユーザ名} with login password '{パスワード}'
10. create database {データベース名} owner {ユーザ名};]
11. CREATE EXTENSION "uuid-ossp"; ※データベースごとに付与となるため注意
12. ¥dx
13. select uuid_generate_v1();
11. ¥q
12. su - {ユーザ名}
13. bashrcに以下の情報は記載したほうがよい
```
export PGDATABASE={データベース名}
export PGUSER={ユーザ名}
export PGPASS={パスワード}
```

13. ファイル作成({テーブル名}_schema.sql)
```
create {テーブル名}  (
  key            char(008)     primary key,
  data1          int8,
  data2          int8,
  data3          int8
);

```
14. psql -f {テーブル名}_schema.sql -d {データベース名}

#### テーブル一覧
* t_file
file_id,dir_id,type,file_name,size,ext,memo,c_date,m_date,m_user
create
```
create table(
file_id    character varying(100)  primary key,
dir_id     uuid,
type       character varying(100),
file_name  character varying(1000),
size       numeric,
ext        varchar(100),
memo       text,
c_date     timestamp with timezone,
m_date     timestamp with timezone,
m_user     character varying(1000)
)
```

```
create table tb_json(
 id  uuid primary key,
 parent_id uuid,
 data jsonb 
);
```

insert
```
insert into t_file values(uuid_generate_v1(),uuid_generate_v1(),'test',100,100,'testtesttest','2018-11-01','2018-11-01',NULL);
```

* t_folder
dir_id,parent_dir_id,dir_name,memo,c_date,mdate,m_user

# Python
1. pip install flask peewee psycopg2

```
from flask import Flask, jsonify, request
from xml.sax.saxutils import *
import json
app = Flask(__name__)

@app.route("/", methods=['GET'])
def hello():
    return "test"


@app.route("/api/<list>/<list2>", methods=['GET','POST'])
def hello2(list,list2):
    result = {
      "Content-Type": "application/json",
      "Answer":{"Text": "aaa"},
      "Param":{"list": escape(list),"list2":escape(list2)}
    }
    return jsonify(result)

if __name__ == "__main__":
    app.run(host='0.0.0.0',port=5000,debug=True)
```

## API一覧
### GET
|url|概要|
|:--|:--|
|http://{FQDN}/{folder or file} |　folder：ファイルの一覧、file：ファイル出力|
|http://{FQDN}/{folder or file}/detail| フォルダ・ファイルの詳細情報|
|http://{FQDN}/{ID}/detail| フォルダ・ファイルの詳細情報出力|

### POST
|url|パラメータ|概要|
|:--|:--|:--|
|http://{FQDN}/{folder or file} | file:ファイル |　folder：ファイルの新規登録、存在していたら更新なし、file：パラメータ{file}|


advance rest client

# nginx

