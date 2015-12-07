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

### Step 3. Start to request Quest backend.

Once authorization is completed successfully, you can start to request Quest backend