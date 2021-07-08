# 从ResTemplate开始
> 来源摘抄自:https://blog.csdn.net/f641385712/article/details/100713622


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

可以使用 Apache 的`HttpClient`.`OkHttp3`.`Netty4`都可以,(需额外导包)
Spring默认使用的是`java.net.HttpURLConnection`

使用工厂创建`ClientHttpRequest` 然后无需关系具体实现
**SimpleClientHttpRequestFactory**
`Spring`的内置实现 client客户端`java.net.HttpURLConnection`

```java
public class SimpleClientHttpRequestFactory implements ClientHttpRequestFactory, AsyncClientHttpRequestFactory {

	private static final int DEFAULT_CHUNK_SIZE = 4096;
	@Nullable
	private Proxy proxy; //java.net.Proxy
	private boolean bufferRequestBody = true; // 默认会缓冲body
	
	// URLConnection's connect timeout (in milliseconds).
	// 若值设置为0，表示永不超时 @see URLConnection#setConnectTimeout(int)
	private int connectTimeout = -1;
	// URLConnection#setReadTimeout(int) 
	// 超时规则同上
	private int readTimeout = -1;
	
	//Set if the underlying URLConnection can be set to 'output streaming' mode.
	private boolean outputStreaming = true;

	// 异步的时候需要
	@Nullable
	private AsyncListenableTaskExecutor taskExecutor;
	... // 省略所有的set方法
	
	@Override
	public ClientHttpRequest createRequest(URI uri, HttpMethod httpMethod) throws IOException {
		
		// 打开一个HttpURLConnection
		HttpURLConnection connection = openConnection(uri.toURL(), this.proxy);
		// 设置超时时间、请求方法等一些参数到connection
		prepareConnection(connection, httpMethod.name());

		//SimpleBufferingClientHttpRequest的excute方法最终使用的是connection.connect();
		// 然后从connection中得到响应码、响应体~~~
		if (this.bufferRequestBody) {
			return new SimpleBufferingClientHttpRequest(connection, this.outputStreaming);
		} else {
			return new SimpleStreamingClientHttpRequest(connection, this.chunkSize, this.outputStreaming);
		}
	}

	// createAsyncRequest()方法略，无非就是在线程池里异步完成请求
	...
}

```


