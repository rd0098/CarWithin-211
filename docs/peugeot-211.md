# 标致 211 仪表投屏（`MotorcycleProfile.peugeot211`）

## 这是什么

标致 211 的仪表投屏走的是**云摩（Yunmo）**方案，和 `kove625X` / `moriniXCape1200` 同一条 `Transport.yunmo` 通路：TCP `192.168.4.1:8200`，4 字节 `FE` 同步头 + 长度 + 校验和的帧，JPEG 画面，尺寸由仪表用 `0x32` / `0x33` 上报。

本仓库新增 `peugeot211` 只是把它显式列出来，单独出现在「当前输出 → 标致」分组里，默认地址 `192.168.4.1`、640×480 基准、10 FPS，并打开 Yunmo 固件容错分支（`yunmoCompatibility`，与 625X 相同）。

## 协议是哪里来的

不是猜的。官方 App `com.peugeotmotor.app` 1.1.3 的包里带着仪表中屏固件 `ESP32-C3-TFT-V20.bin`（ESP32-C3 app image，857 904 字节），从中可以直接拿到：

- AP 凭据：SSID 模板 `SmartWF-0000`（后 4 位取 MAC），默认密码 `12345678`，`WIFI_MODE_AP`，本机地址 `192.168.4.1`
- 监听端口 8200：反汇编建链函数 `0x4200b776` 起，`sockaddr_in @ 0x3fc9b2d8`，`sin_port` 写入 `0x0820`（= `htons(0x2008)`）
- 固件只做 Wi-Fi → SPI 透传（`board_spiSlave.c`），不含 JPEG/LVGL 解码，也不含 `FE FE FE FE` 同步头，说明投屏协议由仪表侧解析，模块只管搬运
- App 侧是云摩 SDK：`YunMoSDK`、`YunMoConnectManager`、`YMDeviceWifiConfig`、`YMNaviUserConfigManager`，`/ymSDK_share.log`；连接参数（`wifiIp`、`wifiPort`、`bluetoothServiceUuid`、`screenProtocolDataFormat`）由服务端下发

## 用法

1. 仪表上长按「左键 + 右键」，直到切到 AP / 互联模式。
2. iPhone「设置 → WLAN」加入 `SmartWF-XXXX`，密码 `12345678`（改过就用改后的）。
3. CarWithin →「Wi-Fi 与网络」保存同名预设 →「Wi-Fi 预设」选中它。
4. 「当前输出」→ 标致分组 → `标致 211`。
5. 「输出设置」确认仪表地址 `192.168.4.1`（端口固定 8200，不可改）。
6. 启动 CarPlay。

投屏期间不要再打开官方标致 App：它同样会占住该 Wi-Fi 和 8200 端口。

## 验证与排障

- 第一次先在电脑上跑握手探针（工作区里的 `yunmo_probe.py`）：加入 `SmartWF-XXXX` 后 `python yunmo_probe.py 192.168.4.1 8200`，应看到 `0xA0 06` 确认和 `0x32`/`0x33` 尺寸，`0x1D` 一到就会落一帧 JPEG。
- 连不上：仪表没进 AP；或端口不是 8200。
- 连上无回包：中屏固件版本低，先用官方 App 把「中屏 + MCU」升到 V20 再试。
- 出画但花屏/错位：看日志里 `Yunmo 协商 WxH`，与仪表实际分辨率比对；若仪表不报尺寸，会按 640×480 发。

## 与 625X 的关系

两者共用 `YunmoConnection`。`kove625X` 参数实际是「固件容错」开关：容忍 513 字节 `0x41` 辅助帧（校验位为 0）、显示模式未确认时仍按上报尺寸发图。标致 211 与 625X 是同一 Wi-Fi 模块家族，因此同样打开；如果实测发现 211 固件不需要，把 `MotorcycleProfile.yunmoCompatibility` 里的 `.peugeot211` 去掉即可。
