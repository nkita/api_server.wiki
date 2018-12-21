connect_db
============
```
# coding:utf-8
import psycopg2, json
from configparser import ConfigParser
config = ConfigParser()
#config.read('~/Desktop/work/Flask/api_server/ini/config.ini')
config.read('../ini/config.ini')

connect_setting = "host=localhost port=5432 dbname=app_db user=app_user password=app_user"

class connect_DB():
    def __init__(self,name):
        pass
    def get_data(self,id):
        with psycopg2.connect(connect_setting) as conn: 
            with conn.cursor() as cur:
                sql =  "SELECT data FROM tb_json where id='"+id+"'"
                try:
                    cur.execute(sql)
                    for row  in cur:
                        data = row[0]
                        rsp = response_format(200,data)
                        return rsp
                    return response_format(404,"No Data")
                except Exception as e:
                    rsp = response_format(500,"System Error")
                    #todo
                    # log e
                    return rsp
    def get_all_data(self):
        with psycopg2.connect(connect_setting) as conn: 
            with conn.cursor() as cur:
                sql =  "SELECT * FROM tb_json limit 100"
                try:
                    cur.execute(sql)
                    return cur.fetchall()
                except Exception as e:
                    rsp = response_format(500,"System Error")
                    #todo
                    # log e
                    return rsp
    def get_parent_id(self,id):
        pass
    def get_child_id(self,paret_id):
        pass
    def insert_data(self,data):
        with psycopg2.connect(connect_setting) as conn: 
            with conn.cursor() as cur:
                sql =  "INSERT INTO tb_json(id,parent_id,data) values (uuid_generate_v1(),NULL,jsonb(%s))"
                try:
                    cur.execute(sql, [json.dumps(data)])
                except Exception as e:
                    rsp = response_format(500,"System Error")
                    print(e)
                    return e
                    #todo
                    # log e
        return "aaa"


def response_format(status,str):
    rsp = {"status":status,"data":str}
    return rsp
```
============


init_py
----
```
# coding:utf-8
from flask import Flask, request, redirect, url_for,jsonify
from lib import nk_log,connect_db
from configparser import ConfigParser

config = ConfigParser()
config.read('ini/config.ini')

# ログ初期設定

app = Flask(__name__)
logger = nk_log.nk_Log(__name__)
logger.debug(config["name"]["value"])

conn = connect_db.connect_DB(__name__)
conn.get_data("4c6031fc-0206-11e9-8e9a-0242ac110002")

# root document
@app.route('/')
def index():
	logger.error("Hello World!")
	logger.debug("Hello World!")
	rsp = conn.get_all_data()
	return  jsonify(rsp)

@app.route('/data/<ID>',methods=['GET'])
def getdata(ID):
	#無害化処理
	#ID=nk_filter(ID)
	#todo file or directory
	logger.debug("Hello World!")
	rsp = conn.get_data(ID)
	return jsonify(rsp)


@app.route('/post/<DATA>',methods=['GET'])
def postdata(DATA):
	conn.insert_data(DATA)
	rsp = conn.get_all_data()
	return  jsonify(rsp)
"""
@app.route('/post', methods=['GET', 'POST'])
def post():
	title = "aa"
	logger.debug("Hello World POST!")
	return "post"
"""
# データベースのファイル一覧を取得
def getlist(ID):

	return "aaa"

if __name__ == '__main__':
	app.debug = True
	app.run(host='0.0.0.0')
```
----