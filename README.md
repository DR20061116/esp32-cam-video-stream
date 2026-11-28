# 📷 ESP32-CAM 网页实时视频监控（Blinker + CameraWebServer）

**ESP32-CAM Web Video Stream (Blinker + CameraWebServer)**

![Board](https://img.shields.io/badge/Board-ESP32--CAM%20AI%20Thinker-blue)
![Camera](https://img.shields.io/badge/Camera-OV2640-green)
![App](https://img.shields.io/badge/App-Blinker-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

基于 ESP32-CAM 的两个可直接烧录的 Arduino 工程：一个用 Blinker 手机 App 远程查看/控制，一个用浏览器直接访问 MJPEG 视频流。适合做远程监控、智能小车第一视角、IoT 摄像头入门。

![ESP32-CAM](media/ESP32-CAM.png)

## 两个工程

| 工程 | 作用 | 入口 |
|---|---|---|
| `arduino/Blinker_ESP32_CAM` | 手机 Blinker App 远程查看视频/控制 | `Blinker_ESP32_CAM.ino` |
| `arduino/CameraWebServer` | 浏览器访问 `http://<IP>/stream` 实时视频 | `CameraWebServer.ino` |

## 硬件

- ESP32-CAM（AI Thinker 模组，OV2640 摄像头）
- USB-TTL 下载器（5 V，带 GND/TX/RX）
- 杜邦线；烧录时 `IO0` 接地，烧录后断开重启

接线（下载模式）：

| ESP32-CAM | USB-TTL |
|---|---|
| 5V | 5V |
| GND | GND |
| U0R (RX) | TX |
| U0T (TX) | RX |
| IO0 | GND（仅烧录时） |

## Arduino IDE 配置

1. 安装 ESP32 开发板包（2.0.x 或更高）。
2. 开发板选择 **AI Thinker ESP32-CAM**。
3. `Partition Scheme` 选 **Huge APP (3MB No OTA/1MB SPIFFS)**。
4. 启用 PSRAM。
5. 上传速度 115200；烧录时 IO0 接地，按 RST 进入下载模式。

## 配置占位符

两个 sketch 里的敏感信息已替换为占位符，烧录前改成你自己的：

```cpp
char auth[] = "YOUR_BLINKER_AUTH";      // Blinker 设备密钥
char ssid[] = "YOUR_WIFI_SSID";         // 2.4G WiFi 名称
char pswd[] = "YOUR_WIFI_PASSWORD";     // WiFi 密码

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
```

> ESP32-CAM 只支持 **2.4 GHz** WiFi。

## 使用

### Blinker App

1. 在 Blinker App 添加设备，复制 auth key 填入 `auth[]`。
2. 编译烧录，打开串口监视器 115200 查看连接状态。
3. 在 App 中查看视频/发送控制指令。

### 浏览器视频流

1. 烧录 `CameraWebServer`，串口打印分配到的 IP。
2. 浏览器打开 `http://<IP>` 进入控制页，或直接访问 `http://<IP>/stream`。
3. 可调分辨率、亮度、对比度等参数。

## 目录结构

```
esp32-cam-video-stream/
├── arduino/
│   ├── Blinker_ESP32_CAM/   # Blinker 手机端
│   └── CameraWebServer/     # 浏览器 MJPEG
├── media/                   # 实物图、原理图
└── README.md
```

## 常见问题

- **烧录失败**：确认 IO0 接地、TX/RX 交叉、5 V 供电足够。
- **画面卡顿**：降低分辨率/帧率，或靠近路由器。
- **连不上 WiFi**：只支持 2.4 GHz；检查 SSID/密码。
- **摄像头初始化失败**：确认板型选 AI Thinker，PSRAM 已启用。

## English Summary

Two ready-to-flash ESP32-CAM Arduino sketches: a Blinker mobile-app remote camera and a browser-based MJPEG stream server. Includes wiring for the AI Thinker board, Arduino IDE settings, and placeholder-based WiFi/Blinker configuration.

## 致谢

- `CameraWebServer` 基于 Espressif 官方示例修改，该部分为 **Apache-2.0**，许可证见 [`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt)。
- `Blinker_ESP32_CAM` 基于 Blinker 官方示例修改（Blinker 库为 MIT）。

## License

本仓库自有代码与修改采用 MIT License，版权归 段睿（DR20061116）所有；`CameraWebServer` 派生部分保留 Apache-2.0，详见 [NOTICE.md](NOTICE.md)。
