### Issues
* use `java.util.Optional` where applicable
* consider path parameters (`/{id}`) in targets
* consider query parameters (`?param=value`) in targets
* What about `HEAD`and `OPTIONS`?
* consider to catch runtime exceptions `WebApplicationException`, `ResponseProcessingExcpetion` (research when they are thrown)
* consider setting headers
* need for adding filters (to the client and/or to the target)
* is asynchronous invocation of necessity
* Logging
