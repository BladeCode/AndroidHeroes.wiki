ADB—Android Debug Bridge
### ADB配置
ADB工具位于SDK的platform-tools目录下，将platform-tools目录添加到系统环境变量中  
CMD命令面板中执行
```
adb version
```
查看如果返回
```
Android Debug Bridge version 1.0.36
```
表示adb命令已经配置好

### ADB常用命令
* 显示系统中全部Android平台  
`android list targets`
* 安装Apk程序之Install  
`adb install -r <local>(如；D:\test.apk)`
* 安装Apk程序之Push,也可用于先手机写入文件  
`adb push <local> <remote>(如：adb push D:\test.apk /system/app/)`
* 删除应用  
`adb remount` (重新挂载系统分区，使系统分区重新可写)   
`adb shell`  
`cd system/app`  
`rm *.apk`    (卸载应用)  
* 从手机获取文件  
`adb pull <remote> <local>(如：adb push /system/temp/ D:\file.txt)`
* 查看Log  
`adb shell` 》 `logcat | grep "abc"`
* 查看系统盘符信息  
`adb shell df`
* 输出所有已经安装的应用  
`adb shell pm list packages -f`
* 查看运行状态  
比如：列出Activity的运行状态,同时过滤“tencent”关键字  
`adb shell dumpsys`  
`dumpsys activity activities | grep "tencent"`
* 录制屏幕  
默认180s，存储在SD卡  
`adb shell screenrecord /sdcard/demo.mp4`  
限制录制时间，如：限制录制10s  
`adb shell screenrecord --time-limit 10 /sdcard/demo.mp4`
