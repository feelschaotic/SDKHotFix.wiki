## SDK热修复使用文档

### 一、接入后打包，生成支持热更的aar

好了，你已经改完了业务SDK代码，现在即将要打包上传到Maven。

1. 修改根目录中 `gradle.properties` 中的业务SDK版本号

![](https://upload-images.jianshu.io/upload_images/3167794-8a1527fa44b9fe17.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**注意：请先改好版本号再进行下面的操作！！！因为版本号会打包进SDK中，用于接口请求补丁分发。同时该版本号也是Maven上SDK的版本号**

2. 打开`gradle.properties` 中 `isAppModule` 开关

![](https://upload-images.jianshu.io/upload_images/3167794-e0d7292ddb5eafb8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](https://upload-images.jianshu.io/upload_images/3167794-4462e07d5a29904f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

3. 运行 `assembleRelease` Gradle

![](https://upload-images.jianshu.io/upload_images/3167794-3e07af5d07ab8352.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

4. 运行结果

成功插桩结果如下：

![](https://upload-images.jianshu.io/upload_images/3167794-07fe6fa483fad216.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

现在我们的SDK已经插桩好，本地打包好了，需要上传到Maven了。

![](https://upload-images.jianshu.io/upload_images/3167794-5f64700a4946ae43.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

> 注：脚本会拦截 uploadTask 获取这个路径插桩成功的 aar ，所以不要移动这个aar喔。

5. 修改开关，把 `isAppModule` 置为 `false`（是的，你没看错，要把开关改回来，因为Application模式没有 uploadArchives Task）

![](https://upload-images.jianshu.io/upload_images/3167794-b70a6b3ad3f5b390.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

6. 运行 `uploadArchives ` Gradle

上传成功即可，如有报错，请见[SDK热修复使用常见问题](https://github.com/feelschaotic/SDKHotFix/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E5%BC%82%E5%B8%B8%E8%87%AA%E6%9F%A5)

7. 这样，你的业务方就可以愉快地使用业务方SDK了。

### 二、写补丁代码

如果线上出了bug，我们需要热更SDK，第一步就是编写补丁代码：

修改代码，在改动的方法上面添加@Modify注解，**对于Lambda表达式请在修改的方法里面调用RobustModify.modify()方法！**
```
	@Modify
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        Log.e("TAG", "我是补丁插入的log");
     }
     //或者是在被修改的方法里面调用RobustModify.modify()方法
     protected void onCreate(Bundle savedInstanceState) {
        RobustModify.modify()
        super.onCreate(savedInstanceState);
        Log.e("TAG", "我是补丁插入的log");
     }
     
```

新增的方法和字段使用 @Add 注解

```
    //增加方法
    @Add
    public String getString() {
        return "Robust";
    }
    //增加类
    @Add
    public class NewAddCLass {
        public static String get() {
           return "robust";
         }
    }
```

支持修复的层级如下图：

![](https://upload-images.jianshu.io/upload_images/3167794-7df36a7db253481d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 三、打补丁

1. 确定打补丁的基准包，例：我针对 1.0.0 下发补丁，那需要找到 1.0.0 插桩 SDK 后在 robustjar 文件夹下生成的 `methodsMap.robust`，找业务方要对应版本的 `mapping.txt`，一起放在 robust 目录下。（没有目录就新建一个）

![](https://upload-images.jianshu.io/upload_images/3167794-efb281d9bf0fce67.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


> 注：如果你的补丁不会用到业务方混淆的 API，例如 Kotlin、Java 的 API，则可以无需 `mapping.txt`文件。

2. 开启 Robust 开关（非必需操作）

![](https://upload-images.jianshu.io/upload_images/3167794-c8e8a21dc5cfd048.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如果有`mapping.txt`，需要开启 Robust 的混淆开关，如果没有则无需操作，默认为 false。

3. 打开`gradle.properties` 中 `isAppModule` 和 `isPatchModule` 开关

![](https://upload-images.jianshu.io/upload_images/3167794-4f8a5a047528038d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

4. 运行 `assembleRelease` Gradle，没错，还是`assembleRelease` GradleTask

![](https://upload-images.jianshu.io/upload_images/3167794-3e07af5d07ab8352.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


5. 补丁制作成功后会停止构建，出现类似于如下的提示，表示补丁生成成功 。

![image.png](https://upload-images.jianshu.io/upload_images/3167794-04d852b17334ada6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 四、上传补丁

1. copy 生成的 patch.jar 到`SDKHotfix`项目的根目录，**补丁生成目录： `XX/build/outputs/robust/patch.jar`**

2. 修改`SDKHotfix`项目根目录的`gradle.properties` 中的版本号、描述、补丁作用的对应sdk包名。

![](https://upload-images.jianshu.io/upload_images/3167794-feb49f16ff288bec.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

3. 运行`SDKHotfix`项目`_uploadPatch` GradleTask

![](https://upload-images.jianshu.io/upload_images/3167794-5982a0fd3529f47f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](https://upload-images.jianshu.io/upload_images/3167794-690e931dc677296b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 五、请求补丁

此时已经成功上传，重新打开你的业务SDK，初始化热修复SDK，就可以看到请求补丁下载后自动应用啦。

![](https://upload-images.jianshu.io/upload_images/3167794-a5e61cec42f6428e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



