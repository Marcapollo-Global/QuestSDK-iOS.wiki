### Step 1. Initialize QuestSDK with your app key.
```objective-c
[[QuestSDK sharedInstance] setAppKey:YOUR_APP_KEY];
```

### Step 2. Authorization
```objective-c
[[QuestSDK sharedInstance] auth:^(NSError *error) {
    if (error) {
        /* handle authorization failure */
        [self log:[error description]];
        return;
    }
    
    /* You can start request Quest backend now! */
}];
```