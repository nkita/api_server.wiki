# nginx + Python + PostgreSQLによるAPIサーバを構築する。

## PostgreSQL
1. yum -y install postgresql postgresql-server.x86_64
2. postgresql-setup initdb
3. systemctl start postgresql
4. su - postgres
5. psql
6. create role {ユーザ名} with login password '{パスワード}'
7. create database {データベース名} owner {ユーザ名};
8. ¥q
9. ファイル作成({テーブル名}_schema.sql)
```
create {テーブル名}  (
  key            char(008)     primary key,
  data1          int8,
  data2          int8,
  data3          int8
);
```
10. psql -f {テーブル名}_schema.sql -d {データベース名}
#### テーブル一覧
* data


# Python


# nginx

