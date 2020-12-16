# Es 在 Kibana中的纯脚本操作(DNL)
## 索引操作
1. 创建索引
```json
PUT 索引名
{
"mappings": {
    "properties": { 
      "uuid":{   #字段名
        "type": "text"  #字段类型
      },
      "userId":{
        "type": "text"
      },
      "standard":{
        "type": "double"
      }
    }
  }
}
```
2. 展示索引
```json
GET _all
GET 索引名
# 查看索引的 状态
GET _cat/indices
```
3. 修改索引
[修改索引涉及操作](https://www.cnblogs.com/akid1994/p/12603409.html)
4. 删除索引
```json
DELETE 索引名
```
## Document(single)相关操作
**1. 添加文档**
```json
POST 索引名/_doc/指定id
{
 "FIELD":"VALUE"
}
```
**2. 更新文档**
除了可以索引和替换文档之外，我们也可以更新文档。不过，请注意尽管 Elasticsearch 没有在后台马上更新。每当我们做一次更新，Elasticsearch 删除旧的文档，然后一次性应用更新索引一个新文档。
2.1简单修改命令如下:
```json
POST 索引名/_update/指定id
{
    "doc": {
        "FIELD": "UPDATE_VALUE"
    }
}
```
2.2 带条件修改命令如下(Upsert)
如果这个索引不存在 则`upsert`元素会作为一个新doc添加进去,否则执行`script`
```json
POST 索引名/_update/1
{
  "script": {
    "source": "ctx._source.counter += params.count",
    "lang": "painless",
    "params": {
      "count": 4
    }
  },
  "upsert": {
    "counter": 1
  }
}
```
2.3Update By Query
```json
POST my-index-000001/_update_by_query?conflicts=proceed
{
  "query": { 
    "term": {
      "user.id": "kimchy"
    }
  }
}
```
**3. 删除文档**
3.1 删除指定
```json
DELETE 索引名/_doc/删除指定doc的id
```
3.2 删除指定查询匹配到的所有文档 Delete By Query API
以下message 是指 对应的字段以及 字段值
```json
POST 索引名/_delete_by_query
{
    "query": {
        "match": {
            "message": "some message" 
        }
    }
}

**4. 查询文档**