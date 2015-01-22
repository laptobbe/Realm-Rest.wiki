The architecture should be based on conventions that you can override if you need to.

# Paths to resources

In the subclass of the RLMObject you could override methods that specify the relative path to this resource on the server. 

`````
objc
// URL on server /cat/64 where 64 is the id of the cat

- (NSString *)restPathToResource {

} 
`````
