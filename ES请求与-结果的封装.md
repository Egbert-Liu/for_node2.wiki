
# 请求的封装
```java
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
## 查询 趋势  类似折线图 按时间点给值
```java
 public Map queryTrend(EsUebaParam param) {
        param.setCount(QUERY_COUNT);
        param.setField(EsQueryTypeConstant.KEY);
        StringBuilder sql = sqlCondition(param);
        if (sql == null) {
            return new HashMap<String, Object>(16);
        }
        Map<String, String> datePoor = EsDataParseUtil.getDatePoor(param.getTimestampEnd(), param.getTimestampStart());
       //datePoor 为 根据 起始时间 得出  INTERVAL  与 FORMAT   列入 大于 365天  INTERVAL  为 1y  FORMAT为  yyyy
        sql.append(" group by date_histogram(field='@timestamp','time_zone'='+08:00','interval'='")
                .append(datePoor.get(EsQueryTypeConstant.INTERVAL)).append("','alias'='yourAlias','format'='")
                .append(datePoor.get(EsQueryTypeConstant.FORMAT)).append("')");
        //date_histogram 为 es 的 一个时间 函数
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
```java
package com.huatai.ueba.webserver.model.common;

public class ResponseTemplate {

    private String status;
    private String message;
    private Object data;

    public ResponseTemplate(String status, String message, Object data) {
        this.status = status;
        this.message = message;
        this.data = data;
    }

    public static ResponseTemplate ok() {
        return new ResponseTemplate("200", "ok", "");
    }

    public static ResponseTemplate ok(Object data) {
        return new ResponseTemplate("200", "ok", data);
    }

    public static ResponseTemplate bad() {
        return new ResponseTemplate("500", "ok", "");
    }

    public static ResponseTemplate bad(String message) {
        return new ResponseTemplate("500", message, "");
    }


    public String getStatus() {
        return status;
    }

    public void setStatus(String status) {
        this.status = status;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    public Object getData() {
        return data;
    }

    public void setData(Object data) {
        this.data = data;
    }
}

```
## 统一的 状态码 管理 
```java
package com.huatai.ueba.webserver.exception;

import lombok.ToString;
@ToString
public enum CommonCode implements ResultCode {
    /**
     * 异常定义
     */

    INVALID_DATE("20001", "日期错误"),

    INVALID_INDEX("20001", "索引获取错误"),

    NULL_PARAM("20001", "参数为空"),

    INVALID_PARAM("500", " 非法参数!"),

    SERVER_ERROR("99999", "抱歉，系统繁忙，请稍后重试！");

    private String code;
    private String message;

    CommonCode(String code, String message) {
        this.code = code;
        this.message = message;
    }

    public String getCode() {
        return code;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    @Override
    public int code() {
        return 0;
    }

    @Override
    public String message() {
        return null;
    }}

```

## Controller层统一的 异常处理
```java
package com.huatai.ueba.webserver.exception;

import com.google.common.collect.ImmutableMap;
import com.huatai.ueba.webserver.model.common.ResponseTemplate;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseBody;

/**
 * @author K0741233
 * @date 2020/2/24
 */
@Component
@ControllerAdvice
public class ExceptionCatch {

    private static final Logger LOG = LoggerFactory.getLogger(ExceptionCatch.class);

    private static ImmutableMap<Class<? extends Throwable>, CommonCode> EXCEPTIONS;
    //ImmutableMap 是guava的 一个不可变集合,可以让java代码也能够创建一个对象常量映射,来保存一些常量映射的键值对
    //不可变,顾名思义说集合不可以被修改,      集合的数据项是 在创建的时候提供,并且在整个生命周期中都不可更改
    //其优点有,1:对不可靠的客户代码库来说它使用安全,可以在未受信任的类库中 这些对象
    // 2.线程安全: 该对象在多线程下安全，没有竞态条件 
    //3.不需要支持可变性, 可以尽量节省空间和时间的开销. 所有的不可变集合实现都比可变集合更加有效的利用内存 (analysis) 
    //4.可以被使用为一个常量，并且期望在未来也是保持不变的

    //immutable对象可以很自然地用作常量，因为它们天生就是不可变的对于immutable对象的运用来说，
   //它是一个很好的防御编程（defensive programming）的技术实践。
    protected static ImmutableMap.Builder<Class<? extends Throwable>, CommonCode> builder = ImmutableMap.builder();


    static {
        builder.put(HttpMessageNotReadableException.class, CommonCode.INVALID_PARAM);
    }

    @ExceptionHandler(CustomException.class)
    @ResponseBody
    public ResponseTemplate customException(CustomException customException) {
        LOG.error("catch exception:", customException.getMessage());
        CommonCode exceptionCode = customException.getExceptionCode();
        return new ResponseTemplate(exceptionCode.getCode(), exceptionCode.getMessage(), "");
    }

    /**
     * 捕获Exception此类异常
     * @param exception
     * @return
     */
    @ExceptionHandler(Exception.class)
    @ResponseBody
    public ResponseTemplate exception(Exception exception){
        LOG.error("catch exception:{}",exception.getMessage());
        if(EXCEPTIONS == null){
            EXCEPTIONS = builder.build();
        }
        //从EXCEPTIONS中找异常类型所对应的错误代码，如果找到了将错误代码响应给用户，如果找不到给用户响应99999异常
        CommonCode commonCode = EXCEPTIONS.get(exception.getClass());
        if(commonCode !=null){
            return new ResponseTemplate(commonCode.getCode(),commonCode.getMessage(),"");
        }else{
            //返回99999异常
            return new ResponseTemplate(CommonCode.SERVER_ERROR.getCode(),CommonCode.SERVER_ERROR.getMessage(),"");
        }


    }

}

```

