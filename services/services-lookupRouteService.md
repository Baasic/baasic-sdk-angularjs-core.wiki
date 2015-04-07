# baasicLookupRouteService

Baasic Lookup Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Lookup Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services  use the same function names as their corresponding services.



* * *

### baasicLookupRouteService.get() 

Parses get route which can be expanded with additional options. Supported items are: - `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicLookupRouteService.get.expand({});               
```


### baasicLookupRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.

Deprecated: true


**Example**:
```js
baasicLookupRouteService.parse('<route>/{?embed,fields,options}').expand({embed: '<embedded-resource>'});
```



* * *

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

