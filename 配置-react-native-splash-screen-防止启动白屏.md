## Android

1、通过创建 `launch_screen.png` 文件并把它们放到 `mipmap-` 文件夹下来自定义你的启动图。安卓会自动选择合适的分辨率，因此你不是必须为所有手机分辨率提供图片。不过，你可以为以下所有分辨率提供启动图：

- mipmap-mdpi
- mipmap-hdpi
- mipmap-xhdpi
- mipmap-xxhdpi
- mipmap-xxxhdpi

2、更新你的 `MainActivity.java` 文件如下：

```java
import android.os.Bundle;
import org.devio.rn.splashscreen.SplashScreen;

public class MainActivity extends ReactActivity {
   @Override
   protected void onCreate(Bundle savedInstanceState) {
     SplashScreen.show(this, true);  // 添加这一句
     super.onCreate(savedInstanceState);
  }
  // ...other code
}
```

## iOS

更新你的AppDelegate.m 文件如下：

```obj-c
#import "AppDelegate.h"

#import <React/RCTBundleURLProvider.h>
#import <React/RCTRootView.h>
#import "RNSplashScreen.h"  // 添加这一句

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // ...other code

    [RNSplashScreen show];  // 添加这一句，这一句一定要在最后
    return YES;
}

@end
```

## 隐藏启动图

### 类组件

```js
import SplashScreen from 'react-native-splash-screen'

export default class WelcomePage extends Component {
    componentDidMount() {
        SplashScreen.hide();
    }
}
```

### 函数组件

```js
const App = () => {
  React.useEffect(() => {
    SplashScreen.hide()
  }, [])
  return (...)
```