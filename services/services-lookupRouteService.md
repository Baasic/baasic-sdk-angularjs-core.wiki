# baasicLookupRouteService





* * *

### baasicLookupRouteService.get() 

Parses get article rating route which can be expanded with additional options. Supported items are: - `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicLoginRouteService.get.expand({});               
```


### baasicLookupRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [github](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
uriTemplateService.parse("route/{?embed,fields,options}").expand({embed: "embeddedResource"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

**Overview:** Lookup route service.


