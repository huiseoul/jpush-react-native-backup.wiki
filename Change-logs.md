## v1.1.5

1. `node_modules/jpush-react-native/index.js`
    ```
    static setupPush() {
      JPushModule.setupPush();
    }
    ```

1. `node_modules/jpush-react-native/ios/RCTJPushModule/RCTJPushModule/RCTJPushModule.m`
    ```
    RCT_EXPORT_METHOD(setupPush) {
     if ([[UIDevice currentDevice].systemVersion floatValue] >= 8.0) {
       //可以添加自定义categories
       [JPUSHService registerForRemoteNotificationTypes:(UIUserNotificationTypeBadge |
                                                         UIUserNotificationTypeSound |
                                                         UIUserNotificationTypeAlert)
                                             categories:nil];
     } else {
       //categories 必须为nil
       [JPUSHService registerForRemoteNotificationTypes:(UIRemoteNotificationTypeBadge |
                                                         UIRemoteNotificationTypeSound |
                                                         UIRemoteNotificationTypeAlert)
                                             categories:nil];
     }
    }
    ```