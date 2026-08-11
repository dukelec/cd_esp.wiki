CD-ESP
=======================================

基于 ESP32-C3 / ESP32-C5 的 CDBUS (RS-485) 无线桥接设备，支持 BLE 和 Wi-Fi
（ESP32-C5 支持 2.4 GHz + 5 GHz 双频 Wi-Fi）。


## 功能特性

 - 透明桥接 BLE 和 Wi-Fi (UDP) 至 RS-485 / CDBUS 总线
 - 可作为代理访问 RS-485 总线上的任意节点，或访问 CD-ESP 本身
 - 可选 AES-256 加密，BLE 和 UDP 可独立开关
 - 支持 mDNS 发现，可通过主机名 `cd-esp-xxxx.local` 访问
 - 通过参数表进行完整配置，支持 BLE、RS-485 或 UDP
 - 固件升级支持 RS-485 IAP、BLE/UDP OTA 或 USB 端口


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

Payload 使用 CDNET 协议编码，详细说明见：
 - https://github.com/dukelec/cdnet
 - https://github.com/dukelec/cdnet/wiki/CDNET-协议简介及示范


### BLE

#### 广播

完整设备名：`CD-ESP XXXX`

`XXXX` 为设备地址最低 2 字节的大写十六进制（byte[1] 在前，byte[0] 在后）。  
示例：`CD-ESP A1B2`

Manufacturer Specific Data：6 字节完整设备地址。

#### Service & Characteristics

Service UUID：`b3340001-56ba-40b1-8ecb-8fe18dfffddd`

Characteristic RX:
 - UUID: `b3340002-56ba-40b1-8ecb-8fe18dfffddd`
 - 属性: `write-no-response`

Characteristic TX:
 - UUID: `b3340003-56ba-40b1-8ecb-8fe18dfffddd`
 - 属性: `notify`


### Wi-Fi Station 模式

初始配置必须通过 BLE 或 RS-485 完成。
设备成功连接到指定 Wi-Fi AP 后，可通过 BLE 或 RS-485 查询其 IP 地址，或通过本地 mDNS 服务发现；
也可以直接使用主机名 `cd-esp-xxxx.local` 访问（`xxxx` 与 BLE 名称后缀相同）。

后续通信使用设备的 UDP 端口 52685 (0xCDCD) 进行数据收发。


## 通信示意图

<img src="https://github.com/user-attachments/assets/cae509fb-f1a7-4c82-80db-a6eda6665d2d" width="100%">

 - (1)：任意 RS-485 节点访问 CD-ESP 本身，例如配置网络。
 - (2)：对应命令 (1) 的响应包，或主动上报的数据包
        （例如 CD-ESP 向 CDBUS GUI Tool 发送调试打印信息）。
 - (3)(5)：通过 BLE 或 UDP 访问 CD-ESP 本身，例如配置网络或查询状态。
 - (4)(6)：对应命令 (3)(5) 的响应包。
 - (7)(9)：BLE 或 UDP 通过 CD-ESP 代理访问 RS-485 总线上的任意节点。
 - (8)(10)：对应命令 (7)(9) 的响应包，或 RS-485 节点主动上报并由 CD-ESP 转发的数据包。
 - (13)(14)：CD-ESP 主动向任意 RS-485 节点发送命令并接收对应的响应包。


## 协议

所有接口均基于 CDNET L0 协议。BLE 和 UDP 上的 CDNET 封装如下：

<img src="https://github.com/user-attachments/assets/b28eac5a-3f45-4e12-ba5d-b8772dac8cdf" width="100%">

 - (1)：最简单模式 —— 单个 CDNET 包原始发送。  
        S-PORT 为源端口，T-PORT 为目标端口，均为 1 字节。  
        包长度范围：2 ~ 253 字节。
 - (2)：多个 CDNET 包拼接。  
        除最后一个外，其余 CDNET 包必须为 253 字节。
 - (3)：带 WHDR 头的完整格式。  
        （多包拼接时限制同 (2)。）
   * WHDR (Wireless Header)：1 字节，最高位恒为 1。
   * A-CNT：2 字节，AES-256 计数器，可选。
   * T-MAC：1 字节，目标 RS-485 节点地址，可选。

建议：
 - BLE：单次发送最大 244 或 495 字节。
 - UDP：单次最多发送 5 个 CDNET 包。


#### 代理规则

 - 当 CDNET 临时端口的 bit5 为 0 时，通信目标为 CD-ESP 本身。
 - 当 bit5 为 1 时，数据包通过 CD-ESP 代理转发到另一端。
 - 来自 RS-485 侧的命令/上报数据包，当目标端口大于 8 时默认代理。

启用代理时：
 - 若目标为 `p_mac` 寄存器指定的 RS-485 节点，则不包含 T-MAC 字段。
 - 否则包含 T-MAC 字段以指定目标 RS-485 节点地址。


### WHDR 定义

| FIELD   | 说明                                        |
|-------- |---------------------------------------------|
| [7]     | 恒为 1（表示该字节为 WHDR）                 |
| [6]     | a_cnt_en                                    |
| [5]     | t_mac_en                                    |
| [4:3]   | frag_type (00: 无分片, 01: 首片, 10: 中间, 11: 末片) |
| [2:0]   | frag_cnt (frag_type ≠ 0) 或 err_code (frag_type = 0) |

分片时，首片的 frag_cnt 可为任意值，后续每片依次 +1。


### 加密与分片

<img src="https://github.com/user-attachments/assets/8de39ad9-508d-4d67-acb5-46ad9a7729f2" width="100%">

该图为同时启用加密与分片的示例，实际收发的数据包为 (3)(4)(5)。
分片数量取决于 payload 总大小和分片长度。  
例如未启用 T-MAC 时，(3)(4)(5) 的 WHDR 依次为：0b11001000、0b11010001、0b11011010。

仅启用加密时，收发的数据包为 (2)。  
例如未启用 T-MAC 时，(2) 的 WHDR 为：0b11000000。

仅启用分片时，分片数据为未加密的明文。  
此时携带明文的 (3)(4)(5) 的 WHDR 依次为：0b10001000、0b10010001、0b10011010。

启用加密或分片时：
 - 解密失败：返回单字节 WHDR 数据包，err_code = 2 (bit[6:3] = 0)。
 - 分片重组失败：收到末片后通过单字节 WHDR 数据包报告错误，err_code = 1 (bit[6:3] = 0)。

建议和限制：
 - 仅在 BLE 启用加密时才建议使用分片。
 - UDP 不支持分片，因为 UDP 数据包足够大，无需分片。


#### AES-256 加密

数据包需要加密时：
 - 设置 `a_cnt_en` = 1 使能加密，并在 WHDR 后追加 2 字节 A-CNT
   （注：发送/接收以及 BLE/Wi-Fi 各自维护独立计数器，共 4 个计数器）。
 - 正式通信前先读取明文 `k_random`（每次上电都会改变）。  
   例如 k_random = 0xabcd1234，默认密码字符串为 "123456"，
   则 AES-256 密钥为字符串 `cd_abcd1234_123456` 的 SHA-256 值，IV 固定为全 0。
 - 同时读取 `k_cnt_rx_ble/udp`（上电默认为 0）。收到加密数据包时 CD-ESP 会比对该计数器：
   不匹配则报错，匹配则计数器自动递增。
 - 对于加密数据包，仅 1 字节 WHDR 保持明文，其后数据均使用 AES-256-CBC 加密，采用 PKCS#7 填充。
 - 启用加密时（`k_en` bit0 对应 BLE，bit1 对应 Wi-Fi），`proxy_sel` 起始的寄存器仍可明文读取。
 - 对于 BLE，启用加密后，连接建立后 8 秒内必须完成首次加密通信，否则连接会被断开。


#### BLE 分片示例

示例 1：

 - BLE 单次传输 495 字节（不含 1 字节 WHDR → payload 为 494 字节）
 - 聚合 8 次传输为一个大包 → 加密数据大小：494 × 8 = 3952 字节
 - AES-256 块大小为 16 字节 → 3952 ÷ 16 = 247 块，刚好对齐，没有带宽浪费。
 - 由于使用 PKCS#7 填充，明文部分要少 1 字节（若明文为 16 字节的整数倍，填充会增加 16 字节）。
 - 开头还有 2 字节 A-CNT，可用于 cdnet_pkt 的明文大小为：
   3952 - 1(pad) - 2(A-CNT) = 3949 字节（若启用 T-MAC，再减 1 字节）。
 - 每个 cdnet_pkt 最大 253 字节：3949 ÷ 253 = 15 × 253 + 154
 - 最终：15 个 253 字节的包 + 最后 1 个 154 字节的包 → 共 16 个 cdnet_pkt。

示例 2：
 - BLE 单次传输 244 字节，聚合 16 次传输为一个大包。
 - 加密后的数据刚好为 AES-256 16 字节块的整数倍。
 - 最终 cdnet_pkt 划分：15 个 253 字节的包 + 最后 1 个 90 字节的包 → 共 16 个 cdnet_pkt。


## 参数表

参数列表（通过 CDNET 端口 #05 读写；`F`：掉电保存，`!`：重启后生效）：

<table>
<tr> <th>Addr</th>   <th>Name</th>              <th>Attr</th>   <th>Type</th>   <th>Default</th>
     <th>Description</th>
</tr>
<tr> <td>0x0000</td> <td>magic_code</td>        <td>R/W</td>    <td>u16</td>    <td>0xcdcd</td>
     <td>固定值，用于检测 flash 中是否存在有效寄存器表</td>
</tr>
<tr> <td>0x0002</td> <td>conf_ver</td>          <td>R/W</td>    <td>u16</td>    <td>0x0201</td>
     <td>寄存器表版本号：高字节为主版本号，低字节为子版本号</td>
</tr>
<tr> <td>0x0004</td> <td>conf_from</td>         <td>R</td>      <td>u8</td>     <td>0</td>
     <td>
        0: 当前为默认配置<br>
        1: 使用 flash 保存的配置<br>
        2: p_mac 及之后为默认配置（仅主版本号匹配）
     </td>
</tr>
<tr> <td>0x0005</td> <td>do_reboot</td>         <td>R/W</td>    <td>u8</td>     <td>0</td>
     <td>写 2: 普通重启</td>
</tr>
<tr> <td>0x0007</td> <td>save_conf</td>         <td>R/W</td>    <td>u8</td>     <td>0</td>
     <td>写 1: 保存当前配置到 flash</td>
</tr>
<tr> <td>0x0008</td> <td>dbg_en</td>            <td>R/W/F</td>  <td>u8</td>     <td>0</td>
     <td>
        0: 不上报调试打印<br>
        1: 上报调试打印
     </td>
</tr>
<tr> <td>0x000c</td> <td>bus_mac</td>           <td>R/W/F!</td> <td>u8</td>     <td>0xfe</td>
     <td>默认串口地址</td>
</tr>
<tr> <td>0x0010</td> <td>bus_baud_l</td>        <td>R/W/F!</td> <td>u32</td>    <td>115200</td>
     <td>首字节默认速率</td>
</tr>
<tr> <td>0x0014</td> <td>bus_baud_h</td>        <td>R/W/F!</td> <td>u32</td>    <td>115200</td>
     <td>后续字节默认速率</td>
</tr>
<tr> <td>0x0018</td> <td>bus_filter_m</td>      <td>R/W/F!</td> <td>u8[2]</td>  <td>0xff 0xff</td>
     <td>组播地址过滤器</td>
</tr>
<tr> <td>0x001a</td> <td>bus_mode</td>          <td>R/W/F!</td> <td>u8</td>     <td>1</td>
     <td>
        0: 传统半双工模式<br>
        1: 仲裁模式<br>
        2: BS 同步模式
     </td>
</tr>
<tr> <td>0x001c</td> <td>bus_tx_permit_len</td> <td>R/W/F!</td> <td>u16</td>    <td>20</td>
     <td>
        空闲后发送等待时间 (10 bits)<br>
        （时间单位：串口 1bit 时长）
     </td>
</tr>
<tr> <td>0x001e</td> <td>bus_max_idle_len</td>  <td>R/W/F!</td> <td>u16</td>    <td>200</td>
     <td>BS 模式最大空闲等待时间 (10 bits)</td>
</tr>
<tr> <td>0x0020</td> <td>bus_tx_pre_len</td>    <td>R/W/F!</td> <td>u8</td>     <td>1</td>
     <td>
        TX 输出前提前使能 TX_EN 的时长 (2 bits)<br>
        （仲裁模式忽略）
     </td>
</tr>
<tr> <td>0x0080</td> <td>p_mac</td>             <td>R/W/F</td>  <td>u8</td>     <td>0x10</td>
     <td>预定义的目标 MAC</td>
</tr>
<tr> <td>0x008d</td> <td>k_en</td>              <td>R/W/F</td>  <td>u8</td>     <td>0x02</td>
     <td>
        - bit0: 1 = 使能 BLE 加密<br>
        - bit1: 1 = 使能 UDP 加密
     </td>
</tr>
<tr> <td>0x008e</td> <td>k_pwd</td>             <td>R/W/F!</td> <td>c8[24]</td> <td>"123456"</td>
     <td>密码字符串</td>
</tr>
<tr> <td>0x00a6</td> <td>ble_itvl_min</td>      <td>R/W/F</td>  <td>u8</td>     <td>6</td>
     <td>BLE 连接间隔最小值</td>
</tr>
<tr> <td>0x00a7</td> <td>ble_itvl_max</td>      <td>R/W/F</td>  <td>u8</td>     <td>12</td>
     <td>BLE 连接间隔最大值</td>
</tr>
<tr> <td>0x00a8</td> <td>wifi_ssid</td>         <td>R/W/F</td>  <td>c8[32]</td> <td>""</td>
     <td>目标 Wi-Fi SSID</td>
</tr>
<tr> <td>0x00c8</td> <td>wifi_pwd</td>          <td>R/W/F</td>  <td>c8[64]</td> <td>""</td>
     <td>目标 Wi-Fi 密码</td>
</tr>
<tr> <td>0x0108</td> <td>wifi_conf</td>         <td>R/W/F</td>  <td>u8</td>     <td>0</td>
     <td>
        bit[3:0]:<br>
        - 0: 断开连接（可提高 BLE 速度）<br>
        - 1: Station 模式<br>
        bit[7:6]（频段，仅 ESP32-C5 等双频芯片有效）:<br>
        - 0: 自动 (2.4 GHz + 5 GHz)<br>
        - 1: 仅 2.4 GHz<br>
        - 2: 仅 5 GHz
     </td>
</tr>
<tr> <td>0x0109</td> <td>proxy_sel</td>         <td>R/W</td>    <td>u8</td>     <td>1</td>
     <td>1: BLE, 2: UDP</td>
</tr>
<tr> <td>0x010a</td> <td>ble_stop</td>          <td>R/W</td>    <td>u8</td>     <td>0</td>
     <td>1: 停止 BLE 广播（可提高 Wi-Fi 速度）</td>
</tr>
<tr> <td>0x0118</td> <td>k_st_ble</td>          <td>R</td>      <td>u8</td>     <td>0</td>
     <td>1: 密码已通过验证（关闭 BLE 加密时始终为 1）</td>
</tr>
<tr> <td>0x011c</td> <td>k_random</td>          <td>R</td>      <td>u32</td>    <td>--</td>
     <td>用于 AES-256 加密</td>
</tr>
<tr> <td>0x0120</td> <td>k_cnt_rx_ble</td>      <td>R</td>      <td>u16</td>    <td>0</td>
     <td>用于 BLE RX 加密的计数器</td>
</tr>
<tr> <td>0x0122</td> <td>k_cnt_tx_ble</td>      <td>R</td>      <td>u16</td>    <td>0</td>
     <td>用于 BLE TX 加密的计数器</td>
</tr>
<tr> <td>0x0124</td> <td>k_cnt_rx_udp</td>      <td>R</td>      <td>u16</td>    <td>0</td>
     <td>用于 UDP RX 加密的计数器</td>
</tr>
<tr> <td>0x0126</td> <td>k_cnt_tx_udp</td>      <td>R</td>      <td>u16</td>    <td>0</td>
     <td>用于 UDP TX 加密的计数器</td>
</tr>
<tr> <td>0x0132</td> <td>ble_mtu_cur</td>       <td>R</td>      <td>u16</td>    <td>--</td>
     <td>BLE 当前连接的 MTU</td>
</tr>
<tr> <td>0x0134</td> <td>ble_itvl_cur</td>      <td>R</td>      <td>u8</td>     <td>--</td>
     <td>BLE 当前连接的连接间隔</td>
</tr>
<tr> <td>0x0148</td> <td>wifi_state</td>        <td>R</td>      <td>u8</td>     <td>0</td>
     <td>
        - bit0 = 1: 正在扫描 Wi-Fi<br>
        - bit1 = 1: Wi-Fi 已连接<br>
        - bit4 = 1: 正在尝试连接 Wi-Fi
     </td>
</tr>
<tr> <td>0x0149</td> <td>remote_ip</td>         <td>R/W</td>    <td>u8[16]</td>  <td>ff...ff</td>
     <td>
        UDP 客户端 IP（ffff 开头 = 无效）<br>
        原始 IP 数据（非字符串）
     </td>
</tr>
<tr> <td>0x015a</td> <td>remote_port</td>       <td>R/W</td>    <td>u16</td>     <td>0xffff</td>
     <td>UDP 客户端 port（0xffff = 无效）</td>
</tr>
<tr> <td>0x015c</td> <td>local_ip0</td>         <td>R</td>      <td>u8[16]</td>  <td>ff...ff</td>
     <td>IPv4 地址</td>
</tr>
<tr> <td>0x016c</td> <td>local_ip1</td>         <td>R</td>      <td>u8[16]</td>  <td>ff...ff</td>
     <td>IPv6 link-local</td>
</tr>
<tr> <td>0x017c</td> <td>local_ip2</td>         <td>R</td>      <td>u8[16]</td>  <td>ff...ff</td>
     <td>IPv6 global / 其它</td>
</tr>
<tr> <td>0x018c</td> <td>local_ip3</td>         <td>R</td>      <td>u8[16]</td>  <td>ff...ff</td>
     <td>IPv6 global / 其它</td>
</tr>
<tr> <td>0x019c</td> <td>scan_start</td>        <td>R/W</td>    <td>u8</td>      <td>0</td>
     <td>1: 开始 Wi-Fi 扫描</td>
</tr>
<tr> <td>0x019d</td> <td>scan_auth</td>         <td>R</td>      <td>u8[20]</td>  <td>00...00</td>
     <td>
        扫描结果之认证模式：<br>
        0: Open<br>
        1: WEP<br>
        2: WPA_PSK<br>
        3: WPA2_PSK<br>
        4: WPA_WPA2_PSK<br>
        ...
     </td>
</tr>
<tr> <td>0x01b1</td> <td>scan_rssi</td>         <td>R</td>      <td>i8[20]</td>  <td>7f...7f</td>
     <td>扫描结果之 RSSI</td>
</tr>
<tr> <td>0x01c5</td> <td>scan_ssid0</td>        <td>R</td>      <td>c8[32]</td>  <td>""</td>
     <td>扫描结果之 SSID</td>
</tr>
<tr> <td>0x01e5</td> <td>scan_ssid1</td>        <td>R</td>      <td>c8[32]</td>  <td>""</td>
     <td>扫描结果之 SSID</td>
</tr>
<tr> <td>...</td>    <td>...</td>               <td>...</td>    <td>...</td>     <td>...</td>
     <td>...</td>
</tr>
<tr> <td>0x0425</td> <td>scan_ssid19</td>       <td>R</td>      <td>c8[32]</td>  <td>""</td>
     <td>扫描结果之 SSID</td>
</tr>
</table>



#### BLE 连接间隔推荐

BLE 连接间隔范围：
 - 默认：6~12
 - Android：更大的间隔可获得更高吞吐（建议 6~36）
 - iOS：更小的间隔可获得更高吞吐（建议 6~12）

规则：传输窗口 ≤ 连接间隔

解释：
 - 对于 Android，更大的连接间隔允许更大的传输窗口，每个间隔内可发送更多数据包，从而提升吞吐量。
 - 对于 iOS，传输窗口固定且很小；减小连接间隔可增加单位时间内的传输窗口数量，弥补窗口小的不足。

注：修改后无需重新连接即可生效。



#### Remote IP / Port

 - 如果 remote_ip 或 remote_port 无效：
   * 若已启用加密，下次加密通信成功时更新为客户端的 IP 和 port。
   * 若未启用加密，下次明文 UDP 通信时更新。
 - 代理响应发往更新后的 remote_ip/port。
 - 客户端在通信前应检查 remote_ip/port：
   * 如果无效，或等于客户端自身的 IP 和 port，表示 CD-ESP 处于空闲可通信状态。
   * 通信完毕后，客户端可将 remote_ip/port 复位为无效，以便其它客户端连接。
   * 如果 remote_ip/port 持续被其它客户端占用，且明文的 k_cnt_rx_udp 寄存器长时间未变化，
     可以认为连接已中断；此时可强制更新 remote_ip/port。



## CDBUS GUI 工具

<img src="https://github.com/user-attachments/assets/2bf82b6d-d027-48b2-95c2-5003a20a9791">



## 编译说明

本项目基于 ESP-IDF v6.0.2。先运行 `source esp-idf/export.sh`，然后执行一次 `src/idf_patchs/patch_all.sh`。  
之后进入 `src` 目录，运行 `idf.py set-target esp32c3`（或 `esp32c5`；仅首次需要），再执行 `idf.py build`。
固件会自动适配所选目标；wifi_conf 的频段位仅在 ESP32-C5 等双频芯片上生效。

固件可通过以下方式升级：
 - 使用 CDBUS GUI 工具，通过 build 目录中的 HEX 文件进行 RS-485 IAP 升级。
 - 通过 BLE OTA（运行 `tests/ble_ota.py`）或 UDP OTA 升级。
 - 通过 USB 调试端口升级。

重启后，CD-ESP 会自动切换到新固件。
