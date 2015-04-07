# baasicLookupService

Baasic Lookup Service provides an easy way to consume Baasic Lookup REST API. In order to obtain a needed routes `baasicLookupService` uses `baasicLookupRouteService`.



* * *

### baasicLookupService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the lookup resources.

Deprecated: true


**Example**:
```js
baasicLookupService.get()
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```



* * *

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

