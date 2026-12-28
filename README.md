# RK3568 智能网关

仓库名沿用 RK3548，实际开发板为 RK3568。STM32F103 负责节点采集和执行器控制，RK3568 运行 Linux 网关；Qt 触屏、Web 页面可以选择 MQTT、ZigBee 或双通道下发指令，读取节点回报。

```text
Qt / Web  ⇄  RK3568 网关  ⇄  STM32F103 节点
                   MQTT / ZigBee
```

| 目录 | 内容 |
| --- | --- |
| [rk3568_gateway](smart_gateway/rk3568_gateway/) | Linux 网关、HTTP/TCP、SQLite、视频 |
| [stm32f103_node](smart_gateway/stm32f103_node/) | FreeRTOS 节点固件 |
| [qt_client](smart_gateway/qt_client/) | Qt 触屏客户端 |
| [web_client](smart_gateway/web_client/) | Web 监控页面 |
| [tools](smart_gateway/tools/) | PC 模拟与通信调试工具 |

先看 [使用指南](使用指南.md) 和 [工程说明](smart_gateway/README.md)。板端部署与无板模拟是不同入口，模拟器目前与新版客户端的状态及控制接口存在差异。
