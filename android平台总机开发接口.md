### 说明
android平台总机开发接口比较简单，大部分的配置需要通过部署的方式预先配置到设备中。当然，总机里也包含了网络部署的模块，可以实现
基于局域网和互联网的自动化部署。
SDK中，大部分接口以独立的java class呈现，我们只需要实例化即可。
一般而言，总机并不需要与用户交互。

### 系统部署模块
```
class : SystemProvision
部署方式有两种：
1.本地部署，就是将deploy.lua, deploy.json,conf.tar.gz文件保存到/sdcard/data/doorkeeper/server/update目录下
  然后执行本地部署。
2.网络部署
  需要提供deploy.json文件即可部署。这个文件怎么来？从服务器通过房间号请求回来。
```

### 连接部署平台
```
class: DeployServer
通过callback接收各种事件和消息，可以连接同时连接多个管理平台。
```

### http 请求
class： HttpRequest
一个实现http/https的请求类实现

### 总机管理接口类
class: IntercomServerManager
这是总机工作的核心类。通过callback接收各种事件和消息。

### 配置
class: IntercomConfigure
