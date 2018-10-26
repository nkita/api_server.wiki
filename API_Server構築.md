# nginx + Python + PostgreSQLによるAPIサーバを構築する。

## PostgreSQL
1. useradd {ユーザ名}
2. yum -y install postgresql postgresql-server.x86_64
3. postgresql-setup initdb
4. systemctl start postgresql
5. su - postgres
6. psql
7. create role {ユーザ名} with login password '{パスワード}'
8. create database {データベース名} owner {ユーザ名};
9. ¥q
11. su - {ユーザ名}
10. ファイル作成({テーブル名}_schema.sql)
```
create {テーブル名}  (
  key            char(008)     primary key,
  data1          int8,
  data2          int8,
  data3          int8
);
```
11. psql -f {テーブル名}_schema.sql -d {データベース名}

#### テーブル一覧
* data


# Python


# nginx

