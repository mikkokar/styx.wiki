# Background

The Styx API as in 0.7 release train was developed for a small internal audience. It was also an experimental "best guess" before any of the plugins existed. 

Since then the audience has expanded and many new plugins have been implemented by different development teams. In the Styx core team we have received feedback and questions. We have made observations. We have identified areas of improvements in the 3rd party API. 

Based on our observations we are introducing a new API. It better decouples the API from certain aspects of Styx implementation. It also makes the API safer and more convenient to use. It will be better for 3rd party consumption. 

The new API:

* Hides the `rx.Observale` behind a new `StyxObservable` interface. This is a significant gain because the Styx team will be able to upgrade to Rx 2 `Flowable` without invalidating the existing API. In fact, we in the Styx team will be able to evolve and optimise the implementation any way we like without breaking the API.

* The new `StyxObservable` interface will be safer than the old `rx.Observable`. This is because the RX observables have lots of operators that are not useful, or are outright dangerous, in the processing of live network traffic. The `StyxObservable` will only expose stream operators that will be meaningful and safe to use in this context. This also helps us to better separate core Styx from the 3rd party code.

* Clear separation of streaming and complete (aka "full", or aggregated) HTTP messages. Old 0.7 API only supports streaming HTTP messages where the message content follows the HTTP headers as a stream of byte buffers. This is exactly what the Styx `Interceptor` API needs. However processing HTTP message content has proven to be clumsy in some situations. Therefore we have introduced new `FullHttpRequest` and `FullHttpMessage` classes. These will be highly useful when having to aggregate or process the HTTP content in full. The new classes will be highly convenient in unit tests.

* Removed some leaked abstractions from Netty, etc.


# Migrating Plugins

## Replace Netty Definitions

Replace Netty HTTP response status codes with Styx equivalents:

* from: `import static io.netty.handler.codec.http.HttpResponseStatus`
* to: `import static com.hotels.styx.api.messages.HttpResponseStatus`

Replace Netty HTTP method names with Styx equivalents:

* from: `import io.netty.handler.codec.http.HttpMethod`
* to: `import com.hotels.styx.api.messages.HttpMethod`

and

* from: `import static io.netty.handler.codec.http.HttpMethod`
* to: `import static com.hotels.styx.api.messages.HttpMethod`

## HTTP Message Builders

### New Import Locations

Static methods for building HTTP messages used to be part of the Builder class. To reduce line noise we have moved the builders up to the message class itself like so:

* from: `import static com.hotels.styx.api.HttpResponse.Builder.response`
* to: `import static com.hotels.styx.api.HttpResponse.response`

The relevant builders from the HttpRequest class have also been moved:

* from: 
```import static com.hotels.styx.api.HttpRequest.Builder.get
import static com.hotels.styx.api.HttpRequest.Builder.head
import static com.hotels.styx.api.HttpRequest.Builder.post
import static com.hotels.styx.api.HttpRequest.Builder.delete
import static com.hotels.styx.api.HttpRequest.Builder.put
import static com.hotels.styx.api.HttpRequest.Builder.patch
```
* to: `import static com.hotels.styx.api.HttpRequest.*`

### Http Message Constructors

```
private HttpRequest httpRequest = new HttpRequest.Builder(HttpMethod.GET).uri("www.google.com").build();
```

Now becomes:

```
private HttpRequest httpRequest = new HttpRequest.Builder(HttpMethod.GET, "www.google.com").build();
```


## Message Body Handling

The new API will represent HTTP messages in two different flavours:

1. Streaming HTTP messages 
2. Full HTTP messages

### Setting Message Content

It is no longer possible to set a fixed content string for a streaming 
HTTP message. The streaming message contents can only be set via `StyxObservable`.
To set a content as a string, or as a chunk of bytes, you would use the new
full HTTP message variant, and convert it to the streaming message. 

This is for your own protection. We don't want you to accidentally use the 
streaming messages in place of full messages.

With the 0.7 AIP it is possible to:

```
 response(OK).body("Hello").build();
```

Now you must:

```
 response(OK).body(StyxObservable.of("Hello", UTF_8)).build()
```

That is, the content string must be wrapped inside of a StyxObservable and the character encoding must be explicitly specified.

The same effect can be achieved with FullHttpResponse abstraction:

```
  FullHttpResponse.response(OK)
      .body("Hello", UTF_8)
      .build()
      .toStreamingResponse();
```

### Aggregating Message Content

Previously it was necessary to use the response.decode method which returns a HttpResponse.DecodedResponse instance. Like so:

```
private ResponseWithBody doRequest(HttpRequest request) {
    return client.sendRequest(request)
            .flatMap(response -> response.decode(byteBuf -> byteBuf.toString(UTF_8), 0x100000))
            .map(ResponseWithBody::new)
            .toBlocking()
            .single();
}
  
protected static class ResponseWithBody {
    private final HttpResponse response;
    private final String body;
 
    private ResponseWithBody(HttpResponse.DecodedResponse<String> decodedResponse) {
        this.response = decodedResponse.responseBuilder().body(decodedResponse.body()).build();
        this.body = decodedResponse.body();
    }
 
    public HttpResponseStatus status() {
        return response.status();
    }
 
    public HttpResponse response() {
        return response;
    }
 
    public String body() {
        return body;
    }
}
```

With new full HTTP messages this is lots easier:

```
private FullHttpResponse doRequest(HttpRequest request) {
    return await(fromRxObservable(client.sendRequest(request))
            .flatMap(response -> response.toFullHttpResponse(0x100000))
            .asCompletableFuture());
}
```

Notes:
* The above example is from an unit test for a Styx plugin. Obviously you wouldn't block the thread in a Styx interceptor!
* `client.sendRequest` still returns an RX observable. It is converted to a `StyxObservable` with `StyxObservables.fromRxObservable` method. This is necessary because `toFullHttpResponse` returns a `StyxObservable` and it needs to be bound into client's response observable.
* A call to `asCompletableFuture` converts `StyxObservable<FullHttpResponse>` to a Java 8 `CompletableFuture<FullHttpResponse>`.
* A call to `await` blocks and waits for the result from `CompletableFuture<FullHttpResponse>`. 
It conveniently converts the checked exceptions from CompletableFuture.get() into RuntimeExceptions, so the doRequest method signature is not polluted.


## Admin Interface Handlers

1. The `HttpHandler.handle` now has a new argument `HttpInterceptor.Context` which needs to be added to each implementation as a second parameter. However, in most cases the parameter can be safely ignored.

2. Admin interface handlers now return a `StyxObservable` instead of `rx.Observable`. 


## The Original Request

The `response.request()` is removed. You need to capture the request object from the `intercept` closure. Also, we *might* provide the original request via HTTP context. But will do this only if there are some really compelling reasons to do so.
