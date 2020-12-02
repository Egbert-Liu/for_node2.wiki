# 增强版@Controller作用
## 1.全局异常处理
在@ControllerAdvice注解类 下使用 @ExceptionHandler 指定 异常类型 并做出处理
```java
@Component
@ControllerAdvice
public class ExceptionCatch {

    private static final Logger LOG = LoggerFactory.getLogger(ExceptionCatch.class);

    private static ImmutableMap<Class<? extends Throwable>, CommonCode> EXCEPTIONS;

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
## 2.全局数据绑定
1. 全局数据绑定功能,可以用来做一些初始化的 数据操作,可以将公共数据定义在 备注解类中,这样在所有的Controller的接口中,都能访问这些数据
2. 定义 全局 数据
```java
@ControllerAdvice
public class MyGlobalData {
    @ModelAttribute(name = "md")
    public Map<String,Object> mydata() {
        HashMap<String, Object> map = new HashMap<>();
        map.put("age", 99);
        map.put("gender", "男");
        return map;
    }
}
```
3. 在Controller接口 中 测试访问数据
```java
@RestController
public class HelloController {
    @GetMapping("/hello")
    public String hello(Model model) {
        Map<String, Object> map = model.asMap();
        System.out.println(map);
        return "hello controller advice";
    }
}
```

## 3.全局数据预处理
使用场景: 在Controller接口中  参数为两个实体类 ,但是两个实体类含有相同的 字段.此时前段传递数据无法区分
**测试实体类**
```java
public class Book {
    private String name;
    private Long price;
    //getter/setter
}
public class Author {
    private String name;
    private Integer age;
    //getter/setter
}
```

**测试接口**
```java
@PostMapping("/book")
public void addBook(Book book, Author author) {
    System.out.println(book);
    System.out.println(author);
}
```
解决方案
1. 给接口中的变量取别名
```java
@PostMapping("/book")
public void addBook(@ModelAttribute("b") Book book, @ModelAttribute("a") Author author) {
    System.out.println(book);
    System.out.println(author);
}
```
2. 进行请求数据预处理
```java
@InitBinder("b")
public void b(WebDataBinder binder) {
    binder.setFieldDefaultPrefix("b.");
}
@InitBinder("a")
public void a(WebDataBinder binder) {
    binder.setFieldDefaultPrefix("a.");
}
```
@InitBinder("b") 注解表示该方法用来处理和Book和相关的参数,在方法中,给参数添加一个 b 前缀,即请求参数要有b前缀.
3. 发送请求
请求发送时,通过给不同对象的参数添加不同的前缀,可以实现参数的区分.

注意点:@ControllerAdvice在使用时可以指定 作用的包目录
```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Component
public @interface ControllerAdvice {
    @AliasFor("basePackages")
    String[] value() default {};

    @AliasFor("value")
    String[] basePackages() default {};

    Class<?>[] basePackageClasses() default {};

    Class<?>[] assignableTypes() default {};

    Class<? extends Annotation>[] annotations() default {};
}
```