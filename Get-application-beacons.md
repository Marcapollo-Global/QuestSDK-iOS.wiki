### Get beacon groups register in your application.

The are beacons grouped by beacon UUID. Each beacon entry has UUID configured while and major and minor are both set 0.

```objective-c
[[QuestSDK sharedInstance] listAppBeacons:^(NSArray *data, NSError *error) {
    if (error) {
        /* Handle failure */
        return;
    }
    
    /* Handle beacon groups */
}];
```