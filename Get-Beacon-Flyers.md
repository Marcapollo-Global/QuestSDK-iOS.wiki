```objective-c
[[QuestSDK sharedInstance] listBeaconFlyers:beacon withComplete:^(NSArray *data, NSError *error) {
    
    if (error) {
        NSLog(@"Error: %@", error);
        /* handle failure */
        return;
    }
    
    /* handle flyers of the given beacon */
}];
```