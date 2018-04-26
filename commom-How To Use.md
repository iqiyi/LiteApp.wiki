# How To Use

iOS

```objective-c
#import "QIYIMPViewNavController.h"
...
    _asset =[[QIYIAssetsImpl alloc] init];
    _delegateImpl = [[QIYIDelegateImpl alloc] init];
    QIYIMPViewNavController* vc = [QIYIMPViewNavController alloc];
    vc = [vc init:_asset delegate:_delegateImpl];
    [self presentViewController:vc animated:YES completion:^{
    }];
```

## 