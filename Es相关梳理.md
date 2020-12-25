# Es 在 Kibana中的纯脚本操作(DNL)
# 索引操作
## 1. 创建索引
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
## 2. 展示索引
```json
GET _all
GET 索引名
 查看索引的 状态
GET _cat/indices
```
## 3. 修改索引
[修改索引涉及操作](https://www.cnblogs.com/akid1994/p/12603409.html)
## 4. 删除索引
```json
DELETE 索引名
```
# Document(single)相关操作
## 1. 添加文档
```json
POST 索引名/_doc/指定id
{
 "FIELD":"VALUE"
}
```
**注:**
1. 当添加的操作 的对应字段 存在 且 字段不是全字段时则 该doc 只会添加该字段
2. 当添加的操作 的对应字段 不存在时 则会 给该索引 自动添加 对应的字段的属性(mappings)
## 2. 更新文档
除了可以索引和替换文档之外，我们也可以更新文档。不过，请注意尽管 Elasticsearch 没有在后台马上更新。每当我们做一次更新，Elasticsearch 删除旧的文档，然后一次性应用更新索引一个新文档。
### 2.1简单修改命令如下:
```json
POST 索引名/_update/指定id
{
    "doc": {
        "FIELD": "UPDATE_VALUE"
    }
}
```
### 2.2 带条件修改命令如下(Upsert)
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
### 2.3Update By Query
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
## 3. 删除文档
### 3.1 删除指定
```json
DELETE 索引名/_doc/删除指定doc的id
```
### 3.2 删除指定查询匹配到的所有文档
 Delete By Query API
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

## 4. 查询文档
### 4.1首先开始 聚合查询`
#### 4.1.1直接聚合统计
```json
GET book_shop/_search    # 统计每个tag下的 文档数量
{
 "size": 0,    			// 不显示命中(hits)的所有文档信息
    "aggs": {
        "group_by_tags": {	// 聚合结果的名称, 需要自定义(复制时请去掉此注释)
            "terms": {
                "field": "tags"
            }
        }
    }
}
```
**注:**
1. 默认情况下, Elasticsearch 对 text 类型的字段(field)禁用了 fielddata;
text 类型的字段在创建索引时会进行分词处理, 而聚合操作必须基于字段的原始值进行分析;
所以如果要对 text 类型的字段进行聚合操作, 就需要存储其原始值 —— 创建mapping时指定fielddata=true, 以便通过反转倒排索引(即正排索引)将索引数据加载至内存中.
**将要分组统计的text field 的fielddata 属指定为 true**
_此处假设 tags 的类型为 text类型_
```json
PUT book_shop/_mapping/it_book
{
    "properties": {
        "tags": {
            "type": "text",
            "fielddata": true
        }
    }
}
```


2. 如果直接向es添加数据 则 es 给默认的字符串会指定两个属性  ,此时可以使用 字段名.keyword 进行聚合查询
#### 4.1.2先检索再聚合
统计name中 含有 jvm的 图书的每个 tag 个数
```json
GET book_shop/_search
{
    "query": {
        "match": { "name": "jvm" }
    }, 
    "aggs": {
        "group_by_tags": {  // 聚合结果的名称, 需要自定义. 下面使用内置的keyword字段: 
            "terms": { "field": "tags.keyword" }
        }
    }
}
```
**拓展**
fielddata 与 keyword 的聚合比较 
* 为某个text字段开启fielddata字段后,聚合分析操作会对这个字段的所有分词分别进行分别聚合,但是获得大部分情况不是我们所需要的的
* 使用keyword内置字段,不会对相关的分词进行聚合,结果可能会更有用
所以推荐使用 text类型字段的内置keyword进行聚合操作
### 4.2 嵌套聚合
#### 4.2.1 先分组再聚合操作
```json
GET book_shop/_search
{
    "size": 0, 
    "aggs": {
        "group_by_tags": {
            "terms": { "field": "tags.keyword" },
            "aggs": {
                "avg_price": {
                    "avg": { "field": "price" }
                }
            }
        }
    }
}
```
#### 4.2.2分组统计再排序
```json
.2 先分组, 再统计, 最后排序
```json
GET book_shop//_search
{
    "size": 0,
    "aggs": {
        "all_tags": {
            "terms": {
                "field": "tags.keyword", 
                "order": { "avg_price": "desc" } // 根据下述统计的结果排序
            },
            "aggs": {
                "avg_price": {
                    "avg": { "field": "price" }
                }
            }
        }
    }
}
```
#### 4.2.3分组 组内再分组然后统计排序
```json
GET book_shop/_search
{
    "size": 0, 
    "aggs": {
        "group_by_price": {
            "range": {
                "field": "price",   #先分组
                "ranges": [
                    { "from": 00,  "to": 100 },
                    { "from": 100, "to": 150 }
                ]
            }, 
            "aggs": {  #组内在分组
                "group_by_tags": {
                    "terms": { 
                    "field": "tags.keyword",
                     "order": { "avg_price": "desc" }
                           }, 
                    "aggs": {#再统计
                        "avg_price": {
                            "avg": { "field": "price" }
                        }
                    }
                }
            }
        }
    }
}
```