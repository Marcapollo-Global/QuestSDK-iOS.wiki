```objective-c
[[QuestSDK sharedInstance] listBeaconNotifications:beacon withComplete:^(NSArray *data, NSError *error) {
    
    if (error) {
        NSLog(@"Error: %@", error);
        /* handle failure */
        return;
    }
    
    /* handle notifications of the given beacon */
}];
```