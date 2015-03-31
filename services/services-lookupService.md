# baasicLookupService

Baasic Lookup Service provides an easy way to consume Baasic Lookup REST API.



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

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

