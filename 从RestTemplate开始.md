# 从ResTemplate开始
## RestTemplate 相关组件
1. ClinetHttpRequestFactory
2. ClientHttpRequestIntereptor
3. ResponseExtractor


```java
// @since 3.0  RestTemplate这个体系都是3.0后才有的
@FunctionalInterface
public interface ClientHttpRequestFactory {	

	// 返回一个ClientHttpRequest，这样调用其execute()方法就可以发送rest请求了~
	ClientHttpRequest createRequest(URI uri, HttpMethod httpMethod) throws IOException;
}

```
![继承树](https://img-blog.csdnimg.cn/20190910214256638.png)