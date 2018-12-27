connect_db
============
```
# coding:utf-8
import psycopg2,psycopg2.extras,json
from configparser import ConfigParser
from flask import Flask, request, redirect, url_for,jsonify

config = ConfigParser()
#config.read('~/Desktop/work/Flask/api_server/ini/config.ini')
config.read('../ini/config.ini')

connect_setting = "host=localhost port=5432 dbname=app_db user=app_user password=app_user"

class connect_DB():
    def __init__(self,name):
        pass
    def get_data(self,id):
        sql =  "SELECT * FROM tb_json where id='"+id+"'"
        result = execute_query(sql)
        if type(result) is list:
            return response_format(200,result)
        else:
            return response_format(500,str(result))

        
    def get_all_data(self):
        sql =  "SELECT * FROM tb_json limit 100"
        result = execute_query(sql)
        if type(result) is list:
            return response_format(200,result)
        else:
            return response_format(500,str(result))
    
    def get_parent_id(self,id):
        pass
    def get_child_id(self,paret_id):
        pass
    def insert_data(self,json_data):
        with psycopg2.connect(connect_setting) as conn: 
            with conn.cursor() as cur:
                sql =  "INSERT INTO tb_json(id,parent_id,data) values (uuid_generate_v1(),NULL,jsonb(%s))"
                try:
                    cur.execute(sql, [json.dumps(json_data)])
                except Exception as e:
                    rsp = response_format(500,"System Error")
                    print(e)
                    return e
                    #todo
                    # log e
        return "aaa"
    def delete_data(self,id):
        sql =  "DELETE FROM tb_json where id='"+id+"'"
        result = execute_query(sql)
        if type(result) is list:
            return response_format(200,result)
        else:
            return response_format(500,str(result))

def fetchall2dict(results,colnames):
    records = []
    for row in results:
        record = {}
        for name in colnames:
            record.update({name:row[name]})
        records.append(record)
    return records

def execute_query(sql):
    with psycopg2.connect(connect_setting) as conn: 
        with conn.cursor(cursor_factory=psycopg2.extras.DictCursor) as cur:
            try:
                cur.execute(sql)
                results = cur.fetchall()
                colnames = [col.name for col in cur.description]
                records = fetchall2dict(results,colnames)
                return records
            except Exception as e:
                return e

def response_format(status,data):
    rsp = {"info":{"status":status,"action":"all","disp_count":len(data)},"records":data}
    return jsonify(rsp)
```
============


init_py
----
```
# coding:utf-8
import json
from flask import Flask, request, redirect, url_for,jsonify
from lib import nk_log,connect_db
from configparser import ConfigParser

config = ConfigParser()
config.read('ini/config.ini')

# ログ初期設定

app = Flask(__name__)
app.config['JSON_AS_ASCII'] = False
logger = nk_log.nk_Log(__name__)
logger.debug(config["name"]["value"])

conn = connect_db.connect_DB(__name__)
param = ['s','e']
param_value = {}

# root document 
@app.before_request
def _before_request():
	#get parameter and filter
	param_value = {}
	for row in param:
		val = "null"
		try:
			val = int(request.args.get(row))
		except Exception as e:
			pass
		if val != "null":
			param_value.update({row:val})
	request._param_value_ = param_value

@app.route('/',methods=['GET','POST'])
def index():
	if request.method == 'GET':
		return  conn.get_all_data()
	elif request.method == 'POST':
		try:
			json_data = request.json
			conn.insert_data(json_data)
			rsp = conn.get_all_data()
			return  rsp
		except Exception as e:
			print e		
			return str(e)
	else:
		return "Not found order"

@app.route('/<ID>',methods=['GET','DELETE','PUT'])
def delete(ID):
	if request.method == 'GET':
		logger.debug("Hello World!")
		rsp = conn.get_data(ID)
		return rsp
	elif request.method == 'DELETE':
		conn.delete_data(ID)
		return str("aa")
	elif request.method == 'PUT':
		return "put"
	else:
		return "Not found order"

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
	app.run(host='0.0.0.0',port=7777)
```
----