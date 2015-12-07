### Get stores registered in your application

```objective-c
[[QuestSDK sharedInstance] listAppStores:^(NSArray *data, NSError *error) {
    
    if (error) {
        /* handle failure */
        return;
    }
    
    /* handle application stores */
}];
```