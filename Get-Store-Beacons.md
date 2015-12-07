### Get beacons in a specified store

```objective-c
[[QuestSDK sharedInstance] listStoreBeacons:store withComplete:^(NSArray *data, NSError *error) {
    if (error) {
        NSLog(@"Error: %@", error);
        /* handle failure */
        return;
    }
    
    /* handle beacons belong to the given store */
}];
```