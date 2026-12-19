# fancyss-Saturn 0.2

基于 fancyss 3.5.30 的 HND V8 / HND 全协议版，适用于带软件中心的兼容华硕路由器固件。支持 AnyTLS、按设备选择出口和实验性多线路 TCP 带宽汇聚。

[下载与安装](#下载与安装) · [0.2 发布说明](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases/tag/saturn-0.2) · [系统截图](#系统截图) · [Java 汇聚端部署](#在统一出口-vps-上部署-java-汇聚端) · [历史版本](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases) · [问题反馈](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/issues)

## 从 0.1 升级

先备份节点、订阅和配置，保留可用的旧安装包。升级期间代理可能短暂中断。**已部署 Java 汇聚端 0.1 的用户无需更换 JAR 或重新生成密钥。**

打开插件的「更新日志」，看它指向哪个仓库：

- **指向本仓库（0.1 更新源修正版）**：点击「检查并更新」或「升级到 0.2」。插件会从本仓库下载同架构的正式版，核对 SHA-256、包型和版本后安装。
- **指向其他仓库（早期 0.1）**：按下方说明离线覆盖安装 0.2 一次，后续即可在线升级。无需先装 0.1 修正版。

## 下载与安装

普通使用只需下载**一个路由器安装包**。优先核对现有插件或固件的 `hnd_v8` / `hnd` 标识，不要只看处理器型号。GitHub 自动生成的 **Source code** 不是插件安装包。

| 安装位置 | 选择依据 | 下载 |
| --- | --- | --- |
| 路由器 · HND V8 | ARMv8 / `aarch64`，固件包型 `hnd_v8` | [fancyss_hnd_v8_Saturn.0.2_full-acl.tar.gz](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases/download/saturn-0.2/fancyss_hnd_v8_Saturn.0.2_full-acl.tar.gz) |
| 路由器 · HND | ARMv7 / `armv7l`，固件包型 `hnd` | [fancyss_hnd_Saturn.0.2_full-acl.tar.gz](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases/download/saturn-0.2/fancyss_hnd_Saturn.0.2_full-acl.tar.gz) |
| 统一出口 VPS（可选） | Java 8 · Spring Boot，沿用 0.1 | [saturn-bond-relay-java-0.1.jar](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases/download/saturn-0.2/saturn-bond-relay-java-0.1.jar) |
| 本地校验 | 以上三个文件的 SHA-256 | [SHA256SUMS.txt](https://github.com/wyhydy/fancyss_hnd_v8_3.5.30_wyhydy/releases/download/saturn-0.2/SHA256SUMS.txt) |

1. 首次安装或离线升级时，下载对应的 `.tar.gz` 和 `SHA256SUMS.txt`。运行 `sha256sum 文件名`（macOS：`shasum -a 256 文件名`）核对摘要，不一致请勿安装。
2. 在「软件中心 → 离线安装」直接上传 `.tar.gz`，**不要解压**。
3. 在线或离线安装完成后，强制刷新插件页，确认标题显示 `fancyss-Saturn(0.2)`。底层版本仍为 fancyss 3.5.30。先验证普通模式下的节点、DNS 和网页访问，再按需启用带宽汇聚。

## 0.2 更新内容

- **链路检测**：减少重复读取配置，未收到结果时自动重试。可在「账号设置」点击「重新检测」；若管理会话失效，页面会提示刷新或重新登录。
- **汇聚状态**：单独显示汇聚是否接入、当前有多少条连接回退到原代理。国内、国外延迟反映主节点的检测结果，不能据此判断汇聚是否提速。
- **统一出口保护（SB02）**：分别检测每条共享隧道。启用回退后，如果隧道持续响应迟缓，或新连接等待汇聚端确认超过 2 秒，新连接可暂走原主节点，出口 IP 可能变化。隧道恢复后，新连接自动回到汇聚；已建立的连接不会迁移或重放。

## 主要功能

- **节点与订阅**：分组管理本地和订阅节点，订阅写入后核验结果，保留已停用订阅的节点。
- **访问控制**：可让设备跟随主节点或使用专用出口，添加时检查重复 IP，并显示可用内存和专用出口的内存预估。
- **DNS 与透明代理**：启动时检查 DNS 服务和透明代理入口，关键规则写入失败时回滚。
- **带宽汇聚**：可按连接分配出口，也可通过统一出口重组同一条 TCP 连接。支持查看汇聚连接数、回退连接数和累计回退原因。

## 系统截图

以下为 Saturn 0.1 的脱敏演示截图，点击可查看原图。0.2 新增的「重新检测」按钮和汇聚状态以实际界面为准。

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

Saturn 0.2 配套使用 Java 汇聚端 0.1。如果现有汇聚端早于配套的 0.1 版，请先升级汇聚端，再升级路由器。以下步骤只在选为统一出口的 Linux VPS 上执行。保留现有 AnyTLS 服务，其他线路不需要再装 Java。汇聚端使用非阻塞 I/O，支持 SB01 / SB02。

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

HND V8 与 HND 两种安装包均通过了本地脚本和浏览器检查。使用 0.1 更新源修正版的更新器，已分别从 GitHub 实际下载对应的 0.2 包，并通过 SHA-256、架构和版本校验。测试止于执行安装脚本前，**未在路由器上实机覆盖安装**。

沿用的 Java 汇聚端 0.1 混淆版已通过 Java 8 启动、SB02 握手、2 路和 20 路互通、500 条应用连接复用与重连测试。
