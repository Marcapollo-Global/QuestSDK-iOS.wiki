Get the store(s) that a given beacon belongs to.

```objective-c
[[QuestSDK sharedInstance] listBeaconStores:beacon withComplete:^(NSArray *data, NSError *error) {
    if (error) {
        NSLog(@"Error: %@", error);
        /* handle failure */
        return;
    }
    
    /* handle store(s) that the given beacon belongs to */
}];

```