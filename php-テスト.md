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
    return rsp
```