The architecture should be based on conventions that you can override if you need to.

# Paths to resources

In the subclass of the RLMObject you could override methods that specify the relative path to this resource on the server. 

```objective-c
// URL on server /cat/64 where 64 is the id of the cat

- (NSString *)restPathToResource {
  return @"/cat/%@";
} 
```

We also need an identifier for the object, this is the primary key of the object. Since we want to update the object and not just add additional once the primary key is necessity.

We need to handle the paths for fetching multiple objects. This will be handled in the same way as the single resource.

```objective-c
- (NSString *)restPathToResources {
  return @"/cats"
}
```

There could be different urls for each HTTP method so we can provide additional methods if this is needed. But we only use these paths if they are present otherwise the return the same paths as the single resource path.

```objective-c
- (NSString *)restPathToResourceGET {
  return @"/cat/%@/details";
}

- (NSString *)restPathToResourcePOST {
  return @"/cat/%@/create";
}

- (NSString *)restPathToResourcePUT {
  return @"/cat/%@/update";
} 

- (NSString *)restPathToResourceDELETE {
  return @"/cat/%@/remove";
} 

```

# Network requests

We need to let the user decide when to do the different requests to create, read, update and delete. It should be very explicit when a sync to the rest service will be done.

Since the purpose is to keep the app in sync with the restful service, we need some way of having the request be executed in a sequential order (We don't want the new PUT request to finish before a old PUT request). **Maybe this should be configurable?**

## Parameters & Headers

# Suggestions for the restful service



