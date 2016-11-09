### Baasic Module Architecture

To get a better understanding of Baasic AngularJS services below are the details of the main architecture to which all the library services conform to.

### SDK Documentation
* [Baasic Application Settings SDK Documentation](../../baasic-sdk-angularjs-app-settings/wiki)
* [Baasic Articles SDK Documentation](../../baasic-sdk-angularjs-articles/wiki)
* [Baasic Dynamic Resource SDK Documentation](../../baasic-sdk-angularjs-dynamic-resource/wiki)
* [Baasic Files SDK Documentation](../../baasic-sdk-angularjs-files/wiki)
* [Baasic Key Value SDK Documentation](../../baasic-sdk-angularjs-key-value/wiki)
* [Baasic Membership SDK Documentation](../../baasic-sdk-angularjs-membership/wiki)
* [Baasic Metering SDK Documentation](../../baasic-sdk-angularjs-metering/wiki)
* [Baasic Notifications SDK Documentation](../../baasic-sdk-angularjs-notifications/wiki)
* [Baasic Security SDK Documentation](../../baasic-sdk-angularjs-security/wiki)
* [Baasic Templating SDK Documentation](../../baasic-sdk-angularjs-templating/wiki)
* [Baasic User Profile SDK Documentation](../../baasic-sdk-angularjs-user-profile/wiki)
* [Baasic Value Set SDK Documentation](../../baasic-sdk-angularjs-value-set/wiki)


### Core Services

* __baasicApp__ service is used to manage Baasic application instances. Multiple AngularJS application instances can be created and coexist at the same time (each will communicate with its corresponding Baasic application).

	For more information please visit the [baasicApp](services-baasicApp) documentation.

* __baasicApiHttp__

    Baasic HTTP service is used to perform low level communication with the Baasic back-end.

	For more information please visit the [baasicApiHttp](services-baasicApiHttp) documentation.

* __baasicApiService__

    This service is used to perform low level model or option transformations before they are sent to the Baasic back-end.

    For more information please visit the [baasicApiService](services-baasicApiService) documentation.
	
* __baasicConstants__

	Baasic constants contain values such as _id_ property name and _model_ property name parameters that can be used in case manual model or option transformation is needed.

### HAL links

Resources returned from Baasic are by default in HAL format and they look similar to this:
```javascript
{
    "key": "<key>",
    "value": "<value>",
    "dateCreated": "2015-01-01T14:24:56.795849Z",
    "dateUpdated": "2015-01-01T14:24:56.795849Z",
    "id": "kZyiWLUzz8dqAjHiO1gxXK",
    "_links": {
        "self": {
            "href": "https://api.baasic.com/<version>/<api-key>/key-values/<key>",
            "templated": false
        },
        "post": {
            "href": "https://api.baasic.com/<version>/<api-key>/key-values",
            "templated": false
        },
        "put": {
            "href": "https://api.baasic.com/<version>/<api-key>/key-values/<key>",
            "templated": false
        },
        "delete": {
            "href": "https://api.baasic.com/<version>/<api-key>/key-values/<key>",
            "templated": false
        }
    },
    "_embedded": { }
}
```

**Note**: The preferred way of accessing Bassic back-end is through use of HAL URIs. For manual access to the HAL URIs you can use this (or similar) code:

```javascript
data.links('put').href
data.links('delete').href
```

For example, you can also create your own `update` function by using Baasic core services:

```javascript
update: function (data) {
    var params = baasicApiService.updateParams(data);
    var url = params[baasicConstants.modelPropertyName].links('put').href;
    var model = params[baasicConstants.modelPropertyName];
    return baasicApiHttp.put(url, model);
},
```


### Extending models

Baasic built-in models can be extended with custom properties by simply setting property values.

```javascript
article.myProperty = 1;
article.myPropertyObject = {
    firstProp: 1,
    secondProp: 2
}

update: function (article) {
    return articleService.update(article);
}
```

This powerful feature allows you to extend all built-in models with custom properties which allows modules like Article to fully suit your needs.