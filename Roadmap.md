Planning additions in bite-sized chunks.

# Version 0.9.0

* Allow naming/classifying routes
* Allow limiting Rules to apply on named/classified routes
* Add option for deep validation of DTOs that encapsulate other DTOs
* Allow multiple resolutions: ['/foo/:id1/:id2' => @Resolve('Foo') Foo1, @Resolve('Foo') Foo2]
* Add resolution caching
* Add route redirects
* Finalize server extension api
* Improve documentation and show extension guides


# Version 0.8.0

* Add type parsing for method arguments. If `/example/:id` is expected to be a number, convert it to a number (if possible)
* Add method arguments validation like DTO validation
* Abstract DTO validators to be extendable. Currently they are hardcoded in the DTOManager
* Add support for constructable, non-static routers and services
* Add @Service injectable
* Alias @Controller as @Router
* Allow Routers to default to '/'
* Add Integer datatype
* Add custom datatype support
* Possibly allow treating the return type of the method as the @ResponseType (default setting)
* Possible allow treating to body type of a param as the DTO (default setting)

# Version 0.7.0

* Resource Resolutions
* Remove Auth
* Throwable Resposne
* HTTP Response Factories
* Default Response/Error Codes with @ResponseCode and @ErrorCode
* Add PATCH Method
* Add @GET, @POST, @PUT, @PATCH, @DELETE