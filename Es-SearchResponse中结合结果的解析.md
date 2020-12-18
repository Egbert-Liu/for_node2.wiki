# 解析如下
```java
package com.huatai.ueba.engine.es;

import com.alibaba.fastjson.JSON;
import com.huatai.ueba.engine.EngineApp;
import com.huatai.ueba.engine.io.elasticsearch.EsSearchUtil;
import com.huatai.ueba.engine.io.elasticsearch.sql.es4sql.exception.SqlParseException;
import org.elasticsearch.action.search.SearchResponse;
import org.elasticsearch.common.xcontent.ObjectParser;
import org.elasticsearch.search.SearchHits;
import org.elasticsearch.search.aggregations.Aggregation;
import org.elasticsearch.search.aggregations.Aggregations;
import org.elasticsearch.search.aggregations.ParsedAggregation;
import org.elasticsearch.search.aggregations.bucket.histogram.Histogram;
import org.elasticsearch.search.aggregations.bucket.histogram.ParsedDateHistogram;
import org.elasticsearch.search.aggregations.bucket.terms.*;
import org.elasticsearch.search.aggregations.metrics.*;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;

import java.util.*;

@SpringBootTest(classes = EngineApp.class)
@RunWith(SpringRunner.class)
public class TestSearchResposeParse {
    
    @Test
    public void testParseSearchResponse() throws Exception {
        String sql_group = "select operator_no,count(*),client_id  from ueba-event-202011 group by operator_no.keyword,client_id.keyword";

        String sql_stats = "select sum(age),avg(age),min(age),max(age),class,name from ueba-event-202019 group by class,name.keyword";

        String sql_stats_keyword = "select sum(age),avg(age),min(age),max(age),class,name from ueba-event-202020 group by class,name";

        String sql_stats_text = "select sum(age),avg(age),min(age),max(age),class,name from ueba-event-202021 group by class.keyword,name.keyword";
        SearchResponse response = EsSearchUtil.getResponse(sql_stats_text);

        Aggregations aggs = response.getAggregations();

        for (Aggregation agg : aggs) {
            covenValue(agg).forEach(map->{
                map.forEach((k,v)->System.out.print(k+"=="+v+"|||"));
                System.out.println("");
            });
            System.out.println("===================");
        }
    }
    
    public List<Map<String,Object>> covenValue(Aggregation value) throws SqlParseException {
        List<Map<String,Object>> list = new ArrayList<>();
           //根据聚合结果的 类型做出 不同的处理  如果聚合是 Nest类型 则需要 递归
        if (value instanceof InternalNumericMetricsAggregation.SingleValue) {
            String name = ((InternalNumericMetricsAggregation.SingleValue) value).getName();
            Map<String,Object> map = new HashMap<>();
             map.put(name,((InternalNumericMetricsAggregation.SingleValue)value).value());
             map.put("type","InternalNumericMetricsAggregation.SingleValue");
            list.add(map);
            return list;
        } else if (value instanceof InternalValueCount) {
            String name = ((InternalValueCount) value).getName();
            Map<String,Object> map = new HashMap<>();
             map.put(name,((InternalValueCount) value).getValue());
             map.put("type","InternalValueCount");
            list.add(map);
            return list;
        } else if (value instanceof InternalTopHits) {//top
            Map<String,Object> map = new HashMap<>();
            SearchHits hits = ((InternalTopHits) value).getHits();
            map.put(value.getName(),"InternalTopHits");
            map.put("InternalTopHits",hits);
            list.add(map);
            return list;
        } else if (value instanceof LongTerms) {//LongTerms 结果封装
            List<LongTerms.Bucket> buckets = ((LongTerms) value).getBuckets();
            for (LongTerms.Bucket bucket : buckets) {
                Map<String,Object> map = new HashMap<>();
                Aggregations aggregations = bucket.getAggregations();
                if(aggregations!=null){
                    for (Aggregation aggregation : aggregations) {
                        List<Map<String, Object>> maps = covenValue(aggregation);
                        for (Map<String, Object> stringObjectMap : maps) {
                            //stringObjectMap.put(bucket.getKeyAsString(),bucket.getDocCount());
                            map.putAll(stringObjectMap);
                        }
                       // list.addAll(maps);
                    }
                }
                map.put(value.getName(),bucket.getKeyAsString());
                map.put("docCount",bucket.getDocCount());
                list.add(map);
            }
            return list;
        }  else if (value instanceof ParsedStringTerms) {//字符串类型结果的 封装
            for (Terms.Bucket parsedBucket : ((Terms) value).getBuckets()) {
               // map.put(parsedBucket.getKeyAsString(), parsedBucket.getDocCount());
                Map<String,Object> map = new HashMap<>();
                Aggregations aggregations = parsedBucket.getAggregations();
                if(aggregations!=null){
                    for (Aggregation aggregation : aggregations) {
                        List<Map<String, Object>> maps = covenValue(aggregation);
                        for (Map<String, Object> stringObjectMap : maps) {
                            //stringObjectMap.put(bucket.getKeyAsString(),bucket.getDocCount());
                            map.putAll(stringObjectMap);
                        }
                       // list.addAll(maps);
                    }
                }
                map.put(value.getName(),parsedBucket.getKeyAsString());
                map.put("docCount", parsedBucket.getDocCount());
                list.add(map);
            }

            return list;
        } else if (value instanceof ParsedDateHistogram) {//日期类型 聚合结果的封装
            for (Histogram.Bucket parsedBucket : ((Histogram) value).getBuckets()) {
                Map<String,Object> map = new HashMap<>();
                Aggregations aggregations = parsedBucket.getAggregations();
                if(aggregations!=null){
                    for (Aggregation aggregation : aggregations) {
                        List<Map<String, Object>> maps = covenValue(aggregation);
                        for (Map<String, Object> stringObjectMap : maps) {
                            //stringObjectMap.put(bucket.getKeyAsString(),bucket.getDocCount());
                            map.putAll(stringObjectMap);
                        }
                        //list.addAll(maps);
                    }
                }
                map.put(value.getName(),parsedBucket.getKeyAsString());
                map.put("docCount", parsedBucket.getDocCount());
                list.add(map);
            }
            return list;
        } else if (value instanceof ParsedValueCount) {//日期类型 聚合结果的封装
            ParsedValueCount value1 = (ParsedValueCount) value;
                Map<String,Object> map = new HashMap<>();
                map.put(value1.getName(),value1.getValueAsString());
                list.add(map);
               return list;
        }else if(value instanceof ParsedSingleValueNumericMetricsAggregation){//指标聚合结果封装
            ParsedSingleValueNumericMetricsAggregation agg =   (ParsedSingleValueNumericMetricsAggregation)value;
            Map<String,Object> map = new HashMap<>();
            map.put(agg.getName(),agg.getValueAsString());
            list.add(map);
            return list;
        } else {
            throw new SqlParseException("unknow this agg type " + value.getClass());
        }
    }

    
}

```