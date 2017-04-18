### Open Issues
* use `java.util.Optional` where applicable
* consider path parameters (`/{id}`) in targets
* consider query parameters (`?param=value`) in targets
* What about `HEAD`and `OPTIONS`?
* consider to catch runtime exceptions `WebApplicationException`, `ResponseProcessingExcpetion` (research when they are thrown)
* consider setting headers
* need for adding filters (to the client and/or to the target)
* is asynchronous invocation of necessity
* securing a `Client` to access resources using HTTPS ([Jersey documentation](https://jersey.java.net/documentation/latest/client.html#d0e5229))
* authenticating requests ([Jersey documentation](https://jersey.java.net/documentation/latest/client.html#d0e5376))
* Logging
