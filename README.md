# fancyss-Saturn 0.1

基于 fancyss 3.5.30 的 HND V8 / HND 全协议版，适用于支持相应软件中心的华硕路由器固件。**普通使用只需一个路由器安装包。** 只有启用「统一出口」时，才需要在出口 VPS 上部署 Java 汇聚端。

## 下载与安装

[Saturn 0.1 发布页与更新说明](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases/tag/saturn-0.1) · [系统截图](#系统截图)

| 安装位置 | 选择依据 | 下载 |
| --- | --- | --- |
| 路由器 · HND V8 | ARMv8 / `aarch64`，固件包型 `hnd_v8` | [fancyss_hnd_v8_Saturn.0.1_full-acl.tar.gz](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases/download/saturn-0.1/fancyss_hnd_v8_Saturn.0.1_full-acl.tar.gz) |
| 路由器 · HND | ARMv7 / `armv7l`，固件包型 `hnd` | [fancyss_hnd_Saturn.0.1_full-acl.tar.gz](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases/download/saturn-0.1/fancyss_hnd_Saturn.0.1_full-acl.tar.gz) |
| 统一出口 VPS | Java 8 · Spring Boot | [saturn-bond-relay-java-0.1.jar](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases/download/saturn-0.1/saturn-bond-relay-java-0.1.jar) |
| 本地校验 | 以上三个文件的 SHA-256 | [SHA256SUMS.txt](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases/download/saturn-0.1/SHA256SUMS.txt) |

请以固件支持的包型为准，优先核对现有插件的 `hnd_v8` 或 `hnd` 标识，不要只看处理器型号。GitHub 自动生成的 **Source code** 不是 Saturn 0.1 安装包。

> **已安装旧版 Saturn 0.1？** 旧包的「检查并更新」仍指向上游。请按下方步骤备份配置，下载上表对应架构的修正版，手动离线覆盖安装一次，再强制刷新插件页。版本号仍为 0.1，已部署的 0.1 Java 汇聚端无需更换。

1. 备份节点、订阅和当前配置，保留可用的旧安装包。如果统一出口的 Java 汇聚端早于配套的 0.1 版，请先升级汇聚端，再升级路由器。
2. 下载匹配的 `.tar.gz`，用 `sha256sum 文件名`（macOS：`shasum -a 256 文件名`）对照 `SHA256SUMS.txt`。校验不一致请勿安装。
3. 在「软件中心 → 离线安装」直接上传 `.tar.gz`，不要解压。安装后强制刷新插件页，确认显示 `fancyss-Saturn(0.1)`。
4. 先用普通模式验证节点、DNS 和网页访问，再按需设置访问控制或带宽汇聚。

## 0.1 主要变化

- **更新与帮助**：「更新日志」打开[本仓库的发布记录](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases)。「检查并更新」只从这里获取更新的 Saturn 正式版，匹配当前架构并校验 SHA-256 后再安装。「插件帮助」提供 Saturn 0.1 使用说明和[问题反馈](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/issues)入口。
- **页面与访问控制**：优化窄屏布局、代理启停和连接状态展示；支持按设备选出口、添加时检查重复 IP，并显示可用内存和专用出口的内存预估。
- **启动与订阅**：为固件参数读取和页面等待增加超时处理，合并重复重载；写入订阅后核验结果，保留已停用订阅的节点。
- **DNS 与透明代理**：检查 DNS 服务和透明代理入口，关键规则写入失败时回滚。
- **带宽汇聚与诊断**：增加两种出口模式，支持查看已接入的协议、汇聚连接数、回退连接数和累计回退原因。

## 系统截图

以下截图来自 Saturn 0.1，使用演示数据，不含真实节点地址、设备信息或密钥。点击图片可查看原图。

| 帐号设置 · 链路状态 | 节点管理 · 分组与延迟 |
| :---: | :---: |
| [![帐号设置与当前链路状态](https://github.com/user-attachments/assets/282d6e97-06de-4d90-a606-6a749c1a572d)](https://github.com/user-attachments/assets/282d6e97-06de-4d90-a606-6a749c1a572d) | [![本地节点与订阅节点分组](https://github.com/user-attachments/assets/51756821-1eec-4dcc-a2f7-fc53e5738ef1)](https://github.com/user-attachments/assets/51756821-1eec-4dcc-a2f7-fc53e5738ef1) |
| **访问控制 · 设备出口** | **带宽汇聚 · 统一出口** |
| [![按设备配置访问规则与专用出口](https://github.com/user-attachments/assets/f904b0e0-001e-45b5-8b93-70f7195edc21)](https://github.com/user-attachments/assets/f904b0e0-001e-45b5-8b93-70f7195edc21) | [![多线路带宽汇聚与统一出口配置](https://github.com/user-attachments/assets/5750870d-a667-4f49-b760-f6ea0cb47a5c)](https://github.com/user-attachments/assets/5750870d-a667-4f49-b760-f6ea0cb47a5c) |

## 带宽汇聚（实验功能，默认关闭）

在「探索功能 → 带宽汇聚」添加 2–20 条不同的 AnyTLS 线路。使用不同的公网 IPv4 节点，并开启证书校验。只有局域网内**跟随主节点**的 IPv4 TCP 代理流量参与汇聚；设备专用出口、DNS、IPv6 和 UDP 保持原设置。

| 模式 | 连接怎样分配 | 是否部署 Java |
| --- | --- | --- |
| 使用各线路出口 | 按新连接轮流分配线路，出口 IP 可能不同。单条连接不会拆分。并发上限 1–128，默认 32。 | 不需要 |
| 使用统一出口 | 同一条 TCP 连接的上、下行数据可以经多条线路传输，在所选 VPS 重组后从一个 IP 出口访问。SB02 共享隧道的应用连接上限为 1–500，首次默认 500。 | 只在统一出口 VPS 部署 |

500 指可复用隧道的应用连接数，不是 500 条物理隧道。多条线路共用瓶颈或延迟差异较大时，速度不一定提高。

## 在统一出口 VPS 上部署 Java 汇聚端

以下步骤只在选为统一出口的 Linux VPS 上执行。保留现有 AnyTLS 服务，其他线路不需要再装 Java。汇聚端使用非阻塞 I/O，支持 SB01 / SB02。

### 1. 准备程序和密钥

用普通服务账号在专用目录中放置上表的 JAR，运行 `java -version` 确认有 Java 8。升级时先停掉旧实例，保留原 `relay.json` 和密钥，避免两个进程争用同一端口。

在路由器上选择「使用统一出口」，指定出口节点及汇聚端端口（默认 `24456`），点击「生成密钥」。也可用 `openssl rand -hex 32` 生成 64 位十六进制密钥。两端必须使用同一把密钥；它用于验证汇聚连接，不是 AnyTLS 密码。不要公开密钥或把配置文件提交到仓库。

### 2. 配置和启动

在 JAR 同目录新建 `relay.json`，将示例中的占位文字替换为真实密钥：

```json
{
  "listen": "127.0.0.1:24456",
  "key": "替换为两端一致的64位十六进制密钥"
}
```

保持监听 `127.0.0.1`，确保出口机上的 AnyTLS 服务能访问这个本地端口，**不要把汇聚端口开放到公网**。此端口不是 AnyTLS 对外服务端口。配置必须是运行账号可读取的普通文件，不能是符号链接。

```sh
chmod 600 relay.json
java -jar saturn-bond-relay-java-0.1.jar relay -config "$PWD/relay.json"
```

看到 `Saturn relay listening on 127.0.0.1:24456` 表示已在本机监听。上面是前台验证命令；长期运行可由 systemd 托管同一命令，使用绝对路径，确保只运行一个实例。

### 3. 接入与排查

回到路由器，核对线路、出口节点、端口及密钥，勾选「启用聚合」并「保存并应用」。刷新状态，确认已接入且协议为 SB02，再用跟随主节点的设备打开新网页，检查汇聚连接数。

- **启动提示无法读取配置**：检查文件路径、运行账号、文件类型和 `600` 权限。
- **未接入或持续回退**：核对两端密钥、端口和本地监听；按时间对照路由器的回退原因与 Java 端的握手、目标建连、断开日志。
- **出口 IP 变化或页面中断**：共享隧道中任一条断开，都可能中断该组已有连接。重连期间，新连接可能回退到原主节点。需要恢复普通模式时，取消「启用聚合」并保存应用。

## 验证范围

两种架构安装包均已通过本地脚本和浏览器检查。发布的混淆版 Java 汇聚端已通过 Java 8 启动、SB02 握手、2 路和 20 路互通、500 条应用连接复用与重连测试。**本次 HND V8 和 HND 修正版均未做实机覆盖安装测试。**
