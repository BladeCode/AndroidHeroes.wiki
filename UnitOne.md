### Android 系统架构  
![architecture](http://7xoc0z.com1.z0.glb.clouddn.com/gitwiki-architecture.png)
* Linux
  Linux层包含：Android系统的核心服务（硬件驱动，进程管理，安全系统，等）
* Dalvik与ART
  Dalvik：程序运行时进行编译
  ART：程序安装时进行编译，以后运行时就不用再编译
* Framework  
![android-framework](http://7xoc0z.com1.z0.glb.clouddn.com/gitwiki-android-framework.png)  
![android-app-framework](http://7xoc0z.com1.z0.glb.clouddn.com/gitwiki-android-app-framework.png)
* Standard libraries  
![standad-libraries](http://7xoc0z.com1.z0.glb.clouddn.com/gitwiki-standad-libraries.png)
* Application
  * Android NDK App  
  ![android-ndk](http://7xoc0z.com1.z0.glb.clouddn.com/gitwiki-ndk.png)
  * Android SDK App  
  SDK包含：Android Manifest,Dalvik Classes,Resource Bundle  

### Android App组件架构
  Android四大组件：Activity,BroadCastReciever,ContentProvider和Service  

### Android系统源代码目录  
* [Android源代码](http://androidxref.com)  
* Android结构关系图  
  >下面源码结构只针对AOSP的Android项目 

  ```
  -Makefile  
  -bionic           (bionic C库)  
  -bootable         (启动引导相关代码)  
  -build            (存放系统编译规则等基础开发包配置)  
  -cts              (Google兼容性测试标准)  
  -dalvik           (Dalvik虚拟机)  
  -development      (应用程序开发相关)  
  -external         (Android使用的一些开源的模块)  
  -frameworks       (Framework框架核心)  
  -hardware         (厂商硬件适配层HAL代码)  
  -out              (编译完成后的代码输出目录)  
  -packages         (应用程序包)  
  -prebuilt         (x86和arm架构下预编译资源)  
  -sdk              (sdk及模拟器)  
  -system           (底层文件系统库，应用及组件)  
  -vendor           (厂商定制代码)  
  ```

### Android系统目录  
```
* /system/app/        存放系统App目录  
* /system/bin/        存放Linux自带的组件  
* /system/build.prop  存放系统的属性信息  
* /system/fonts/      存放系统字体目录  
* /system/framework/  存放系统的核心文件，框架层  
* /system/lib/        存放几乎所有共享库(.so)文件  
* /system/media/      存放系统提示音，系统铃声  
* /system/usr/        存放用户配置文件，如：键盘布局，共享，时区文件等

* /data/app/          存放用户安装的App或者升级的App  
* /data/data/         存放App的数据信息，文件信息，数据库信息等，以包名的方式来区分各个应用  
* /data/system/       存放手机的各项系统信息  
* /data/misc/         存放大部分的Wi-Fi，VPN信息  
```