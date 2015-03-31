# baasicApp

`baasicApp` service is used to manage Baasic application instances. Multiple AngularJS application instances can be created and coexist at the same time (each will communicate with its corresponding Baasic application).



* * *

### baasicApp.all() 

Returns a list of app applications.


**Example**:
```js
baasicApp.all();               
```


### baasicApp.get() 

Returns a specified application reference.


**Example**:
```js
baasicApp.get("<api-key>");               
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

