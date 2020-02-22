## Android

1、通过创建 `launch_screen.png` 文件并把它们放到 `mipmap-` 文件夹下来自定义你的启动图。安卓会自动选择合适的分辨率，因此你不是必须为所有手机分辨率提供图片。不过，你可以为以下所有分辨率提供启动图：

- mipmap-mdpi
- mipmap-hdpi
- mipmap-xhdpi
- mipmap-xxhdpi
- mipmap-xxxhdpi

2、打开 `launch_screen.xml` 的注释

3、更新你的 `MainActivity.java` 文件如下：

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

1、准备图片

如果有设计师资源，请 ui 同学提供以下尺寸的图片

- 640x960
- 640x1136
- 750x1334
- 828x1792
- 1125x2436
- 1242x2436

如果你没有设计师资源，可以使用 [图标工厂](https://icon.wuruihong.com/) 自行生成

2、添加 LaunchImage

![](https://i.loli.net/2019/09/16/SpIYPmE7MHTzw6o.png)

3、将准备好的图片拖到下图红框的区域

![](https://i.loli.net/2019/09/16/bBO1u4PAaWLdMqV.png)

4、你在 `buildSetting` 中搜索 `launch`,可看到 `Asset Catalog Launch Image Set Name` 你只要把对应的`LaunchImage` 名称设置上去就好了:

![image.png](https://i.loli.net/2020/02/21/dXqnrGc2sWK4aVP.png)

5、清空 Launch Screen File

![image.png](https://i.loli.net/2020/02/21/oyFKjUY1RZwtf45.png)

6、最后别忘了把 `Info.list` 的 `UILaunchStoryboardName` 删除:

```xml
<key>UILaunchStoryboardName</key>
<string>LaunchScreen</string>
```

7、更新你的AppDelegate.m 文件如下：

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