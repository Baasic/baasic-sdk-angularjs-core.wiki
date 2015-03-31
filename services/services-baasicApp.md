# baasicApp

`baasicApp` service is used to manage Baasic application instances. Multiple AngularJS application instances can be created and coexist at the same time (each will communicate with its corresponding Baasic application).



* * *

### baasicApp.create() 

Create an application.


**Example**:
```js
var app = baasicApp.create("<api-key>", {
    apiRootUrl : "api.baasic.com",
    apiVersion : "<version>" // for beta please use "beta" as a desired version
});      
```


### baasicApp.all() 

Returns a list of all applications.


**Example**:
```js
baasicApp.all();               
```


### baasicApp.get() 

Returns a specified application.


**Example**:
```js
baasicApp.get("<api-key>");               
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

