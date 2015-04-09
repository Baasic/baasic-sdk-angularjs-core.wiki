# baasicLookupService

Baasic Lookup Service provides an easy way to consume Baasic Lookup REST API end-points. In order to obtain a needed routes `baasicLookupService` uses `baasicLookupRouteService`.



* * *

### baasicLookupService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the lookup resources.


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

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

