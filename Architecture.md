The architecture should be based on conventions that you can override if you need to.

# Paths to resources

## Specify path in the subclass

In the subclass of the RLMObject you could override methods that specify the relative path to this resource on the server. 

## Path with identifier

We also need an identifier for the object, this is the primary key of the object. Since we want to update the object and not just add additional once the primary key is necessity.

## Path to multiple objects

We need to handle the paths for fetching multiple objects. This will be handled in the same way as the single resource.

```objective-c
+ (NSString *)restPathToResources {
  return @"/cats"
}
```

## Defaults

### Single object
This is what we should do for single objects as a default if the http method is GET, PUT, DELETE

```
/<lowerCaseClassName>/<primaryKeyValue>
```

This is what we should do for single objects as a default if the http method is POST

```
/<lowerCaseClassName>
```

### Multiple objects

For multiple objects we should append an 's' to the end of the class name as a default.

```
/<lowerCaseClassName>s
```

## Different paths for different HTTP methods

There could be different urls for each HTTP method so we can provide additional methods if this is needed. But we only use these paths if they are present otherwise the return the same paths as the single resource path.

```objective-c
+ (NSString *)restPathToResourceGET {
  return @"/cat/%@/details";
}

+ (NSString *)restPathToResourcePOST {
  return @"/cat/%@/create";
}

+ (NSString *)restPathToResourcePUT {
  return @"/cat/%@/update";
} 

+ (NSString *)restPathToResourceDELETE {
  return @"/cat/%@/remove";
} 

```

# Network requests

We need to let the user decide when to do the different requests to create, read, update and delete. It should be very explicit when a sync to the rest service will be done.

## Base URL

We should allow the user to set a base URL per realm, but also per model object class if needed. If one is set for the realm this will be the default and any base url defined in the model object will overload that. The URL should be added to the realm object and as class methods for any model objects that want a different base URL. This will allow the user to build a structure where you have one realm that interacts with multiple API's. The user will also be able to have a separate Realm for each API.

```objc
//Set the base url on a realm
[realm restSetBaseURL:url];

//Implement a method on the model object to provide a specific base url
+ (NSURL *)restBaseURL {
  return [NSURL URLFromString:@"http://www.example.com/"];
}

```

## Keeping in sync

Since the purpose is to keep the app in sync with the restful service, we need some way of having the request be executed in a sequential order (We don't want the new PUT request to finish before a old PUT request). **Maybe this should be configurable? [#2](/laptobbe/Realm-Rest/issues/2)** 

## Parameters & Headers

We need to let the user add parameters and headers to the requests. These parameters might not always be the same, not even for the same type of request. So we let the user send them when they call the method.

## Persistent network queue

We want to persist the requests so that they can be rerun if there was a network failure for example. We also need some rules for when the request is remove. **Maybe they user should be able to configure what counts as a failure, something that can be retried and a success? [#3](/laptobbe/Realm-Rest/issues/3)**

## Completion

We should give the user the opportunity to do something when a resource request completes. Since we want to persist the requests. We can't rely on the caller still being alive, so a block based API will not work. Instead we should use NSNotifications with specific information about the request. Such as what model object (id), raw http response, success or failure, detailed NSError, status of request (if request was removed or will be retried). Each model class should have it's own notification to avoid having to check if this notification was for the model object being worked on.

```objective-c
// Regestring for callback notifications
[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(catRequestComplete:) name:[Cat restNotification] object:nil];
```
## Example

We should also have versions of these class methods that accept a specific realm.

```objective-c
// Fetching a cat
[Cat restGetWithId:id parameters:paramsDictionary headers:headersDictionary];

// Creating cat
[Cat restPostWithId:id parameters:paramsDictionary headers:headersDictionary];

// Updating cat
[Cat restPutWithId:id parameters:paramsDictionary headers:headersDictionary];

// Delete cat
[Cat restDeleteWithId:id parameters:paramsDictionary headers:headersDictionary];

```

## Based on existing object

We should also let the user perform rest request on a existing model object. The model object should not need to be refetched, based on the [autoRefresh](http://realm.io/docs/cocoa/0.80.0/api/Classes/RLMRealm.html#//api/name/autorefresh) feature of realms. In this case we should translate the object into JSON to send to the backend. And give the user the ability to add additional parameters and headers.

```objective-c
// Fetching a cat
[self.cat restGetWithParameters:paramsDictionary headers:headersDictionary];

// Creating cat
[self.cat restPostWithParameters:paramsDictionary headers:headersDictionary];

// Updating cat
[self.cat restPutWithParameters:paramsDictionary headers:headersDictionary];

// Delete cat
[self.cat restDeleteWithParameters:paramsDictionary headers:headersDictionary];
```

# Mapping model objects

We should take advantage of the existing [Realm-JSON project](https://github.com/matthewcheok/Realm-JSON) to help with the JSON mapping. It uses methods on the model class to determine how we should parse the incoming and outgoing JSON.

## Other transport protocols

We will start by supporting only JSON, eventually we could add support for other formats if the demand for it is high enough.

# Classes

## RestMapper
Responsible for mapping objects returned from network requests into model objects.

## RestRequestBuilder
Responsible for construction network request from a model object, parameters and headers.

## RestRequestQueue
Responsible for dequeuing network requests and performing them. Based on KTBTaskQueue to persist the requests to disk and execute in order.

## RestNotifier
Responsible for notifying the application.  

## RestPathFinder
Responsible for identifying the path for a specific operation and model object. 

## RestOrchestrator
Responsible for initiating the REST process and passing information between the different steps.

# Categories

## RLMObject+Rest
Adds the instance and class methods for CRUD operation as well as the multi get function.

## RLMRealm+Rest
Adds the base url property to a realm object.

# Protocols

## RestModelObjectProtocol
Protocol for the path methods and base url methods on a RLMObject subclass.

# Dependencies

* [Realm](https://github.com/realm/realm-cocoa)
* [NSString-URLEncode](https://github.com/kevinrenskers/NSString-URLEncode)
* [NSURL+QueryDictionary](https://github.com/itsthejb/NSURL-QueryDictionary)
* [KTBTaskQueue](https://github.com/kevboh/KTBTaskQueue)
* [AFNetworking](https://github.com/AFNetworking/AFNetworking)
