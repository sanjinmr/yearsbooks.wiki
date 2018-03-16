
为了提高webview加载游戏流畅性，对已知的一些框架做了简单调研。调研结果如下：

### 一、Crosswalk Project Web

  &emsp;Crosswalk是一款开源的Web引擎，其基于 Chromium/Blink 的应用运行环境。采用Chromium内核并持续更新维护，使基于Crosswalk的Web应用充分享有Chromium的功能与性能优势，以及较好的平台一致性. 同时，支持最新的H5的API(WebGL，WebAudio，WebRTC，Gamepad，WebSocket，Presentation等)。并且在低端Android设备上也能流畅运行。   
  &emsp;Crosswalk Crosswalk是一款开源的Web引擎，其基于 Chromium/Blink的应用运行环境，对于混合开发的轻量级应用尤为受欢迎。 它允许Web开发者将他们的应用打包成系统的应用安装包，获得与本地应用一致的体验。   
  &emsp;同时也支持多个应用同时使用一个Crosswalk库的共享模式，仅当应用第一次启动并且发现系统还没有相应的Crosswalk库时才提示用户下载安装.目前是大多数情况下开发者将Crosswalk直接嵌入到应用本身。在这种嵌入模式下Web应用开发者可以完全控制Crosswalk的更新。如果将Crosswalk直接嵌入到应用中，你会发现你的apk激增20~50M体积，这一点也是使用时的让人犹豫不决的地方。不过如果将该产品用在自己的智能硬件上，可以暂时忽略这个问题。 
   
补充1、下面是可以作为参考的相关链接：
  
官网：https://crosswalk-project.org/   
中文官网：https://crosswalk-project.org/index_zh.html   
教程：   
[Crosswalk 开发浅析，忘掉那些Webview的坑](http://blog.csdn.net/sslinp/article/details/51607237)   
[Crosswalk 集成到 Android Studio ](http://blog.csdn.net/u010057266/article/details/53414099)      
[Crosswalk基本用法示例(Demo)](http://blog.csdn.net/nmyangmo/article/details/73105712)    
[android高性能webview之crosswalk](http://blog.csdn.net/zx6733090/article/details/54881644)      
[放弃WebView，使用Crosswalk做富文本编辑器](http://www.cnblogs.com/ct2011/p/4100132.html)    
 
补充2、几点说明   
a、android系统最低版本要求16    
b、[点击查看最新Crosswalk版本](https://download.01.org/crosswalk/releases/crosswalk/android/maven2/org/xwalk/xwalk_core_library/)    
c、由于增加了apk体积，可能会需要瘦身（分开加载动态库），但是woobo是自己的产品，暂时可以忽略这个问题      

### 二、基于X5内核的WebView —— X5Webview

  &emsp;腾讯浏览服务基于腾讯X5内核解决方案（包括内核和云服务），能够有效解决传统移动web技术面临的普遍问题，同时能极大扩展应用(Hybrid App)内浏览场景的服务能力。   
  &emsp;在剔除掉SuperWebview后，就找到了腾讯旗下的基于X5内核的webview（下文称之为X5Webview）。X5Webview有如下优点：   
  &emsp;SDK提供的JAR包约250K 速度快、省流量等 方便快捷的替换原生的WebView。   
  &emsp;初见时十分高兴，遂将项目中部分原生的WebView替换为X5WebView。并在公司的大部分机型上进行测试，效果还是比较满意的。但是有如下缺点： app启动后需要初始化，有时候X5内核没有初始化完成就需要打开H5页面就会造成页面打不开。但是初次初始化完成后，app启动初始化时间就很短了。   
  &emsp;后来还是决定替换X5Webview，因为当时某些机型又出现H5页面无法打开的状况。用原生的webview反倒是可以显示。后登陆其官网寻找问题，也没有及时得到解答。app初始化需要下载X5内核也是一大弊病，目前我没有找到将X5内核内置到app中的方法，导致有时第一次下载App时可能体验不是很好，尤其是当app H5页面较多时更是突出。  
  &emsp;暂时so包不支持64位处理器，如果需要兼容64位，在64位手机上需要让AP以32位模式运行。   
  &emsp;具体可以参考：http://x5.tencent.com/tbs/guide/sdkInit.html。   

### 三、Android 平台新工具— Chrome custom tabs

  &emsp;它是一款必须以最新的Chrome45浏览器为基础使用的工具，如果你需要在Android平台上的App中打开网页，它将为用户更好、更快地以更贴近原App的形式显示出来。     
  &emsp;Chrome custom tabs 目前被正式应用在 Chrome 45 浏览器上，而当你在使用 Custom tabs 时，除了它本身的功能之外，你还可以同时使用许多 Chrome 之前就具有的功能，比如可以存储密码、自动填充、便捷搜索。除此之外，Custom tabs 还同 Chrome 使用一样的 cookies，这意味着你可以在使用 Chrome 浏览器时进行无缝连接。举个例子，「如果一个用户之前就在 Chrome 浏览器上登陆过，那么当他通过 App 使用 Custom tabs 时，他将会自动登陆该账户。」   
  &emsp;Chrome custom tabs 对开发者们来说，使用也并不十分麻烦，只需更改现有视图内容的一些参数而已，进行基本的融合也只需要额外的几行代码；并且 Custom Tabs Support Library 也可以帮助你更轻松地完成这些复杂的融合程序。   
  &emsp;如果你是一个 Android 平台的开发者，并且对 Chrome custom tabs 也感兴趣的话，那就来试试吧，它支持任何一个可运行 Chrome 45 的 Android 版本。开发者手册在此：[developer url](https://developer.chrome.com/multidevice/android/customtabs)。    

### 四、SuperWebview 

  &emsp;APICloud 创业公司，靠谱程度有待观察。   
  &emsp;SuperWebview查看官方文档，更倾向于web开发，不能直接替换WebView，在选择的过程中直接剔除掉了。   
  &emsp;具体可以参考：http://docs.apicloud.com/Dev-Guide/SuperWebview-guide-for-android。 

### 五、ChromiumView似乎不再维护了 调研结果暂略

总结：目前看好的两种框架为：Crosswalk和腾讯X5内核。