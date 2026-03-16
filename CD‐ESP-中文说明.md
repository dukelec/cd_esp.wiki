CD-ESP
=======================================

基于 ESP32C3 的 CDBUS (RS-485) 无线桥接设备，支持 BLE 和 Wi-Fi.


## 通信接口

### RS-485
 - 默认波特率：115200 bps
 - 最高速率：50 Mbps
 - 默认地址：0xfe

底层协议为 CDBUS，帧格式如下：  
`src, dst, len, [payload], crc_l, crc_h`

每帧包含 3 字节头部、可变长度 payload，以及 2 字节 CRC（与 Modbus CRC 相同）。  
更多 CDBUS 协议信息请参考：
 - https://cdbus.org

payload 使用 CDNET 协议编码，详细说明见：
 - https://github.com/dukelec/cdnet/wiki/CDNET-协议简介及示范


### BLE

#### 广播：

完整设备名：`CD-ESP XXXXXX`

`XXXXXX` 为设备 MAC 地址的前 3 字节。  
示例：`CD-ESP dc1ed5`

Manufacturer Specific Data：6 字节完整设备地址。

#### Service & Characteristic：

Service UUID：`b3340001-56ba-40b1-8ecb-8fe18dfffddd`

Characteristic RX:
 - UUID: `b3340002-56ba-40b1-8ecb-8fe18dfffddd`
 - 属性: `write-no-response`

Characteristic TX:
 - UUID: `b3340003-56ba-40b1-8ecb-8fe18dfffddd`
 - 属性: `notify`


### WiFi Station 模式

初始配置必须通过 BLE 或 RS-485 完成。  
成功连接到指定 Wi-Fi AP 后，可以通过 BLE 或 RS-485 查询设备 IP，
也可以通过本地 mDNS 发现，或直接使用主机名 `cd-esp.local` 访问。

后续通信使用 UDP 端口 52685 (0xCDCD) 进行数据收发。


## 通信示意图

<img src="https://github.com/user-attachments/assets/cae509fb-f1a7-4c82-80db-a6eda6665d2d" width="100%">


 - (1)：任意 RS-485 节点访问 CD-ESP 本身，例如配置网络
 - (2)：对应命令 (1) 的响应包，或主动上报的数据包  
        （例如 CD-ESP 向 CDBUS GUI Tool 发送调试打印信息）
 - (3)(5)：通过 BLE 或 UDP 访问 CD-ESP 本身，例如配置网络或查询状态
 - (4)(6)：对应命令 (3)(5) 的响应包
 - (7)(9)：BLE 或 UDP 通过 CD-ESP 代理访问任意 RS-485 总线节点
 - (8)(10)：对应命令 (7)(9) 的响应包，或 RS-485 节点主动上报并由 CD-ESP 转发的数据包
 - (13)(14)：CD-ESP 主动向任意 RS-485 节点发送命令并接收响应


## 协议

所有接口均基于 CDNET L0 协议。  
BLE 和 UDP 上的 CDNET 封装如下：

<img src="https://github.com/user-attachments/assets/b28eac5a-3f45-4e12-ba5d-b8772dac8cdf" width="100%">

 - (1)：最简单模式 —— 单个 CDNET 包原始发送  
        S-PORT 为源端口，T-PORT 为目标端口，均为 1 字节  
        包长度范围：2 ~ 253 字节
 - (2)：多个 CDNET 包拼接  
        除最后一个外，其余 CDNET 包必须为 253 字节
 - (3)：带 WHDR 头的完整格式  
        （多包拼接时限制同 (2)）
   * WHDR (Wireless Header)：1 字节，最高位恒为 1  
   * A-CNT：2 字节，AES256 计数器，可选  
   * T-MAC：1 字节，目标 RS-485 节点地址，可选

建议：
 - BLE：单次发送最大 244 或 495 字节
 - UDP：单次最多发送 5 个 CDNET 包


#### 代理规则

 - CDNET 临时端口 bit5 = 0 → 目标为 CD-ESP 本机
 - bit5 = 1 → 通过 CD-ESP 代理转发到另一端
 - RS485 的命令/上报，当目标端口 > 8 时默认代理

启用代理时：

 - 若目标为 `p_mac` 指定的 RS-485 节点，则不包含 T-MAC
 - 否则包含 T-MAC 指定目标节点


### WHDR 定义

| FIELD | 说明 |
|-------|--------------------------------|
| [7]   | 恒为 1，表示该字节为 WHDR |
| [6]   | a_cnt_en |
| [5]   | t_mac_en |
| [4:3] | frag_type (00 无分片, 01 首片, 10 中间, 11 末片) |
| [2:0] | frag_cnt (frag_type ≠ 0) 或 err_code (frag_type = 0) |

分片时：
首片 frag_cnt 可为任意值，后续逐次 +1


### 加密与分片

<img src="https://github.com/user-attachments/assets/8de39ad9-508d-4d67-acb5-46ad9a7729f2" width="100%">


该图为启用加密 + 分片示例，实际发送为 (3)(4)(5)  
分片数取决于 payload 总大小和分片长度。  
若未启用 T-MAC：(3)(4)(5) 的 WHDR 为 0b11001000, 0b11010001, 0b11011010

仅加密时，发送为 (2)  
譬如 T-MAC 未使用时 WHDR 为 0b11000000

仅分片时，分片为明文  
此时明文版本的 (3)(4)(5) 的 WHDR 为 0b10001000, 0b10010001, 0b10011010

错误处理：
 - 解密失败 → 返回 1 字节 WHDR： err_code = 2 (bit[6:3] = 0)
 - 重组失败 → 最后片返回 1 字节 WHDR： err_code = 1

建议和限制：
 - BLE 加密时才建议使用分片
 - UDP 不支持分片


#### AES256 加密

需要加密时：
 - 设置 a_cnt_en = 1 使能加密，WHDR 后追加 2 字节 A-CNT
   （发送/接收 和 BLE/WiFi 各自独立计数器，总共 4 个计数器）

 - 正式通讯前先读取明文 k_random（每次上电都会改变）  
   示例：k_random = 0xabcd1234, 密码 = "123456"
   AES key = SHA256("cd_abcd1234_123456"), IV = 全 0

 - 而且要读取 k_cnt_rx_ble/udp（每次上电默认为 0）。接收时 CD-ESP 会比对，相同计数器自增，否则报错。

 - 对于加密的数据包，仅第一字节 WHDR 不加密，后续使用 AES256-CBC + PKCS#7

 - 启用加密时 (`k_en` bit0 for BLE; bit1 for Wi-Fi)：proxy_sel 之后寄存器仍可明文读取

 - 对于 BLE：连接后 8 秒内必须完成首次加密通信，否则会断连


#### BLE 分片示例

示例 1:

 - BLE 单次传输 495 bytes (不含 1 字节 WHDR → 494 bytes payload)
 - 一个大包传输 8 次 → 加密的数据大小：494 × 8 = 3952 bytes
 - AES block 大小为 16 字节 → 3952 ÷ 16 = 247 blocks，刚好合适没有多余
 - 由于使用 PKCS#7 padding, 明文数据要减少一个字节（如果是 16 字节的整数倍，最后 padding 会增加 16 字节）
 - 开头还有 2 字节 A-CNT, cdnet_pkt 总的明文数据大小是：
   3952 - 1(padding) - 2(A-CNT) = 3949 bytes (如果存在 T-MAC, 再多减 1 字节)
 - 由于每个 cdnet_pkt 最大 253 bytes: 3949 ÷ 253 = 15 × 253 + 154
 - 最终: 15 个 253-byte packets + 最后 1 个 154-byte packet → 总共 16 个 cdnet_pkt


示例 2:

 - BLE 单次传输 244 bytes, 一个大包传输 16 次
 - 加密后的数据刚好 AES256 16-byte blocks 的整数倍
 - 最终: 15 个 253-byte packets + 最后 1 个 90-byte packet → 总共 16 个 cdnet_pkt


## 参数表

参数列表：

<img src="https://github.com/user-attachments/assets/2bf82b6d-d027-48b2-95c2-5003a20a9791">

注意：
 - ble_stop 之后不保存到 flash
 - 表版本 0x0200


#### conf_ver

地址：0x0002, 类型：uint16_t

参数表版本


#### do_reboot

地址：0x0005, 类型：uint8_t

写 2 重启


#### save_conf

地址：0x0007, 类型：uint8_t

写 1 保存配置到 flash


#### k_en

地址：0x0092, 类型：uint8_t

 - bit0: 为 1 启用 BLE 加密  
 - bit1: 为 1 启用 UDP 加密

不使用蓝牙内置加密


#### k_pwd

地址：0x0094, 类型：char[24]

密码字符串，默认 "123456"


#### k_st_ble, 类型：uint8_t

地址：0x0118

 - 0: 密码未通过验证  
 - 1: 密码已验证（未启用加密时，始终为 1）


#### ble_itvl_min/max

Address: 0x00A6 / 0x00A7; Type: uint8_t

BLE 连接间隔：
 - 默认 6~12
 - Android 建议 6~36  
 - iOS 建议 6~12

规则：传输窗口 ≤ 连接间隔

解释:
 - 对于 Android, 大的连接间隔允许大的传输窗口, 允许一个连接间隔内发送更多数量 packets, 提升吞吐量。
 - 对于 iOS, 传输窗口固定很小; 减小连接间隔可以增加单位时间内传输窗口的数量。

#### ble_stop

Address: 0x010A; Type: uint8_t

 - 1 停止广播（不使用 BLE 时可以提高 WiFi 传输速度）
 - 0 恢复广播  


#### proxy_sel

Address: 0x0109; Type: uint8_t

选择当前代理通道：
 - 1 BLE（默认）
 - 2 WiFi


#### wifi_ssid/pwd

目标路由器信息  
SSID ≤ 32 bytes, PWD ≤ 64 bytes


#### wifi_conf

Address: 0x0108; Type: uint8_t

 - 0 断开（断开可以提高 BLE 通讯速度）
 - 1 连接


#### wifi_state

Address: 0x0148; Type: uint8_t

Bits:
 - bit0 扫描
 - bit1 已连
 - bit4 正在连
 - bit7 禁用（硬件上电初始化前是此值）
 - 其它位保留 (0)


#### remote_ip/port

 - remote_ip: 16-byte uint8_t[] array (raw IP data, not string)
 - remote_port: uint16_t port number

默认: remote_ip = ff...ff, 前两个字节为 ff 表示无效 ip; remote_port = 0xFFFF 表示无效 port.

行为:
 - 如果 remote_ip 或 remote_port 有效:
   * 当使能了加密, 每当加密通讯成功时，更新为客户端的 IP 和 port
   * 当不使能加密, 普通 UDP 通讯也会更新
 - 代理回包发往更新后的 remote_ip/port
 - 客户端在通讯前应该检查 remote_ip/port:
   * 如果无效, 或等于客户端本身的 ip 和 port, CD-ESP 是空闲可以通讯的状态
   * 通讯完毕后, 客户端应该设置 remote_ip/port 为无效，以便其它客户端连接
   * 如果 remote_ip/port 持续被其它客户端占用，且明文的 k_cnt_rx_udp 寄存器长时间未更新,
     可以认为连接已经中断; 此时可以强制更新 remote_ip/port.

#### local_ip

CD-ESP 连接路由器后分到的 IP 地址：
 - 首个地址: IPv4 地址
 - 第二个地址: IPv6 link-local 地址
 - 后续的地址: 其它 IPv6 地址

#### scan_start

写 1 扫描 WiFi


#### scan_auth/rssi/ssid

WiFi 扫描结果


## 编译说明

基于 IDF v6.0-beta1，先运行 `source esp-idf/export.sh`，然后执行一次 `src/idf_patchs/patch_all.sh`。  
之后进入 `src` 目录，运行 `idf.py set-target esp32c3`（仅首次需要），然后执行 `idf.py build`。

固件可通过以下方式升级：
 - 使用 CDBUS GUI 工具，通过 build 目录中的 HEX 文件进行 RS-485 IAP 升级。
 - 运行 `tests/ble_ota.py` 进行 OTA 升级（或通过 UDP 进行 OTA）。
 - 通过 USB 调试端口升级。

重启后，CD-ESP 会自动切换到新固件。
