
# 请求的封装
```
package com.huatai.ueba.webserver.table.es;
import com.fasterxml.jackson.annotation.JsonFormat;
import lombok.Data;

import java.util.Date;

@Data
public class EsUebaParam {
    private Integer pageSize = 10;
    private Integer size = 1;
    private String sorter = "@timestamp_descend";
    private String indexName;
    private Long timestampStart;
    private Long timestampEnd;
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss", timezone = "GMT+16")
    private Date dateStart;
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss", timezone = "GMT+16")
    private Date dateEnd;
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss", timezone = "GMT+16")
    private Date date;
    private String operatorNo;
    /**
     * 关键字
     */
    private String keyword;
    private String groupBy;
    private Integer count;
    private String field;
    private String eventName;
    /**
     * 查询类型:空->事件
     * alert-告警
     */
    private String queryType;

    /**
     * 字段来源 -匹配表es_field_origin_name
     */
    private Integer fieldOrigin;
    /**
     * 0-待处理 1-处理中 2-已处理 3-误报
     */
    private Integer status;
    /**
     * index _id
     */
    private String uuid;
}
```
## 查询 按时间聚合
```
 public Map queryTrend(EsUebaParam param) {
        param.setCount(QUERY_COUNT);
        param.setField(EsQueryTypeConstant.KEY);
        StringBuilder sql = sqlCondition(param);
        if (sql == null) {
            return new HashMap<String, Object>(16);
        }
        Map<String, String> datePoor = EsDataParseUtil.getDatePoor(param.getTimestampEnd(), param.getTimestampStart());
        sql.append(" group by date_histogram(field='@timestamp','time_zone'='+08:00','interval'='")
                .append(datePoor.get(EsQueryTypeConstant.INTERVAL)).append("','alias'='yourAlias','format'='")
                .append(datePoor.get(EsQueryTypeConstant.FORMAT)).append("')");
        LOGGER.info("query es trend sql:{}", sql);
        String str = JSON.toJSONString(EsSearchUtil.searchByWhere(sql.toString()));
        Map<String, Map<String, Integer>> map = JsonUtil.parseObject(str.substring(1, str.length() - 1), Map.class);
        Map<String, Integer> yourAlias = EsDataParseUtil.sortMapByValueOrKey(param.getField(), map.get("yourAlias"));
        Map<String, Object> resultMap = new LinkedHashMap<>(16);
        if (yourAlias != null && yourAlias.size() > 0) {
            resultMap.putAll(yourAlias);
        }
        resultMap.put(EsQueryTypeConstant.INTERVAL, datePoor.get(EsQueryTypeConstant.INTERVAL));
        return resultMap;
    }
```

# 结果的封装
