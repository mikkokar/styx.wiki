# Background

The Styx API as in 0.7 release train was developed for a small internal audience. It was also an experimental "best guess" before any of the plugins existed. Since the the audience has expanded and numerous plugins have been implemented. 

To meet these demands we are introducing a new API. It decouples Styx implementation from certain aspects of the API and also makes the API overall safer and more convenient to use. In short, better for 3rd party consumption. The new API:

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
