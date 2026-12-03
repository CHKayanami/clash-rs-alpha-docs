# TUN 虚拟网卡接管

TUN 模式允许 `clash-rs` 在操作系统中创建虚拟网卡（Virtual Network Adapter），并通过自动配置系统路由表将全系统或指定网段的 TCP/UDP 流量全面接管至代理核心，无需各个应用程序主动配置代理。

---

## 快速启用配置速查

### 全平台通用模式

```yaml
tun:
  enable: true
  stack: smoltcp
  device: "utun1989"
  inet4-address: "172.18.0.1/30"
  inet6-address: "fdfe:dcba:9876::1/126"
  auto-route: true
  auto-detect-interface: true
  dns-hijack:
    - "0.0.0.0:53"
  strict-route: true
```

### Linux `auto-redirect` 透明重定向模式（推荐用于 Linux）

```yaml
tun:
  enable: true
  stack: smoltcp
  device: "tun0"
  inet4-address: "172.18.0.1/30"
  inet6-address: "fdfe:dcba:9876::1/126"
  auto-route: true
  auto-redirect: true            # 使用 nftables 自动重定向流量，TCP 走高效 redirect 监听器
  auto-detect-interface: true
  strict-route: true
  dns-hijack:
    - "any:53"
  route-exclude-address:
    - "192.168.0.0/16"
  route-exclude-address-set:     # 引用 ipcidr 类型的 rule-providers 实现防火墙层直连旁路
    - "cn-ip"
```

---

## 字段规格与参数全览表

| 配置字段 | 类型 | 是否必填 | 默认值 | 详细说明与取值 |
| :--- | :--- | :--- | :--- | :--- |
| **`enable`** | 布尔值 | **必填** (若使用 TUN) | `false` | 是否开启 TUN 虚拟网卡接管模式。 |
| **`stack`** | **枚举字符串** | 可选 | `smoltcp` | **TCP/IP 网络协议栈实现**。默认即使用 `smoltcp`（`gvisor` 为兼容别名）；旧配置中的 `system`、`mixed` 等其他值也会回退至 `smoltcp` 并输出警告日志，详见下方枚举说明。 |
| **`device`** | 字符串 | 可选 | `"utun1989"` | 虚拟设备标识符（别名: `device-id`, `device-url`）。macOS 必须包含 `utun` 前缀（如 `utun1989`）；Linux 可写作 `dev://tun0` 或 `tun0`；也支持传入已打开的文件描述符 `fd://3`。开启 `auto-redirect` 时必须为合法 Linux 接口名（1–15 字节 ASCII 字母、数字、`_`、`.`、`-`），且不能为 `fd://`。 |
| **`enable-tcp`** | 布尔值 | 可选 | `true` | 是否在 TUN 中处理 TCP 流量（别名: `tcp`）。若设为 `false`，则仅转发 UDP/ICMP 数据（在 `auto-redirect` 模式下也不会启动 TCP redirect 监听器）。 |
| **`inet4-address`** | 字符串 (CIDR) | 可选 | `"172.18.0.1/30"` | TUN 虚拟网卡分配的 IPv4 地址与掩码前缀（别名: `gateway`）。默认段避开了常见 `198.18.0.1/16` Fake-IP 池，避免与 `auto-redirect` 内部 DNS 劫持地址冲突。 |
| **`inet6-address`** | 字符串 (CIDR) | 可选 | `"fdfe:dcba:9876::1/126"` | TUN 虚拟网卡分配的 IPv6 地址与掩码前缀（别名: `gateway-v6`）。省略或设为 `null` 将不配置 TUN IPv6 地址（`auto-redirect` 下会自动跳过 IPv6 重定向）。 |
| **`auto-route`** | 布尔值 | 可选 | `false` | 是否由核心自动安装全局策略/默认路由（别名: `route-all`）。开启 `auto-redirect` 时此项必须为 `true`。 |
| **`auto-redirect`** | 布尔值 | 可选 | `false` | **Linux 专属**。启用基于 `nftables` 的自动流量重定向，需同时配合 `auto-route: true` 使用。TCP 通过 `dstnat redirect` 直达内部监听器，UDP/ICMP 打标进入 TUN。详见下方专节。 |
| **`auto-detect-interface`**| 布尔值 | 可选 | `false` | 是否自动探测并动态追踪操作系统默认物理出口网卡的变化（如在 Wi-Fi 与有线网切换时自动更新路由）。 |
| **`route-address`** | 字符串列表 | 可选 | `[]` | 指定进入 TUN 的目标 IPv4/IPv6 网段（别名: `routes`；也可分写为 `inet4-route-address` / `inet6-route-address`）。<br>• `auto-route: false` 时安装为静态路由。<br>• `auto-redirect: true` 时仅重定向匹配网段，其余直连。 |
| **`route-exclude-address`** | 字符串列表 | 可选 | `[]` | 明确排除在 TUN 之外的 IPv4/IPv6 网段（也可分写为 `inet4-route-exclude-address` / `inet6-route-exclude-address`），匹配流量将直接绕过代理直连。 |
| **`route-address-set`** | 字符串列表 | 可选 | `[]` | **Linux `auto-redirect` 专属**。引用 [规则提供者](/configuration/rule-providers) 中已定义的 `behavior: ipcidr` 规则集名称，仅重定向命中集合的目标流量，支持热更新。 |
| **`route-exclude-address-set`** | 字符串列表 | 可选 | `[]` | **Linux `auto-redirect` 专属**。引用 [规则提供者](/configuration/rule-providers) 中已定义的 `behavior: ipcidr` 规则集名称，命中集合的目标流量直接旁路直连（如 `cn-ip`、`private`），支持热更新。 |
| **`include-interface`** | 字符串列表 | 可选 | `[]` | **Linux `auto-redirect` 专属**。网卡白名单。仅接管列出网卡的流量，其余网卡直接旁路放行。须为合法 Linux 网卡名。 |
| **`exclude-interface`** | 字符串列表 | 可选 | `[]` | **Linux `auto-redirect` 专属**。网卡黑名单。排除这些网卡的流量，不进入重定向。须为合法 Linux 网卡名。 |
| **`include-uid`** | 整数列表 (u32) | 可选 | `[]` | **Linux `auto-redirect` 专属**。本机进程 UID 白名单，仅重定向指定用户 UID 发起的流量。 |
| **`exclude-uid`** | 整数列表 (u32) | 可选 | `[]` | **Linux `auto-redirect` 专属**。本机进程 UID 黑名单，排除指定用户 UID 发起的流量。 |
| **`strict-route`** | 布尔值 | 可选 | `false` | **Linux 严格路由模式**。启用黑洞路由保护，防止流量在异常情况下泄漏到默认物理网卡。 |
| **`dns-hijack`** | 布尔值 或 列表 | 可选 | `false` | 截获发往 DNS 端口的请求并交由 Clash DNS 处理。填 `true` 劫持所有 53 端口；也可填规则列表（支持 `tcp://`、`udp://` 前缀、CIDR 及自定义端口，如 `["any:53", "udp://8.8.8.8:53", "tcp://1.1.1.1:53"]`）。 |
| **`mtu`** | 整数 (u16) | 可选 | `1500` | 虚拟网卡最大传输单元 (MTU)。Windows 平台默认为 `65535`。 |
| **`gso`** | 布尔值 | 可选 | `false` | **Linux 专属**。开启通用分段卸载 (Generic Segmentation Offload) 以提升大包吞吐率（非 Linux 平台将忽略）。 |
| **`udp-timeout`** | 整数 (秒) | 可选 | 系统默认 | UDP 会话闲置老化超时时长。 |
| **`file-descriptor`** | 整数 (i32) | 可选 | 无 | 传入外部程序预先创建并传递的文件描述符（与 `device: "fd://3"` 等效；**不可与 `auto-redirect: true` 同用**）。 |
| **`route-table`** | 整数 (u32) | 可选 | `2468` | **Linux 专属**。策略路由表索引 (别名: `iproute2-table-index`)。 |
| **`iproute2-rule-index`** | 整数 (u32) | 可选 | `9000` | **Linux 专属**。策略路由规则优先级序号。 |
| **`so-mark`** | 整数 (u32) | 可选 | `0x162` (`354`) | **Linux 专属**。核心自身出站流量的路由绕过标记（未配置且 Linux 下开启 `auto-route` 时默认 `0x162`；若配置了顶层 `routing-mark` 会将其覆盖）。开启 `auto-redirect` 时不可设为 `0`、`0x163` (`355`) 或 `0x164` (`356`)。 |

---

## Linux `auto-redirect` 使用说明

`auto-redirect` 是面向 **Linux** 的自动化透明接管模式。开启后无需手动配置防火墙规则，TCP 流量会直接重定向至核心处理，UDP/ICMP 进入 TUN 转发，同时会自动兼容 OpenWrt `fw4` 防火墙放行并适配宿主机 `rp_filter` 设置，在路由器和本机场景下都能兼顾吞吐性能与直连分流。

### 使用前置要求

::: warning 注意事项
1. **仅支持 Linux**：在其他操作系统上开启 `auto-redirect: true` 会报错无法启动。
2. **需要 `nftables` 与权限**：系统需已安装 `nft` 命令（位于 `PATH` 中），且以 `root` 或具备 `CAP_NET_ADMIN` 权限运行。
3. **必须同时开启 `auto-route: true`**：否则配置校验无法通过。
4. **必须使用托管 TUN 网卡**：不能与 `device: "fd://..."` 或 `file-descriptor` 同时使用；`device` 以及 `include-interface` / `exclude-interface` 中的网卡名称必须为合法 Linux 接口名（1–15 个 ASCII 字符，仅允许字母、数字、`_`、`.`、`-`，且不能为 `.` 或 `..`）。
5. **避开保留 `so-mark`**：若显式设置了 `so-mark`（或全局 `routing-mark`），不能为 `0`，也不能与内部保留值 `0x163`（355）或 `0x164`（356）冲突。
:::

### DNS 劫持与网段配置注意

- **避免使用单主机掩码与 Fake-IP 冲突**：开启 `auto-redirect` 且启用 `dns-hijack` 时，核心会从 `inet4-address` / `inet6-address` 中分配网关后的下一个地址用于内部 DNS 劫持。因此 TUN 网段**不能设为 `/32` 或 `/128`**，且该网段**不能与 Fake-IP 池重叠**（包括 `dns.fake-ip-range` / `dns.fake-ip-range6` 与 `dns2` 中的 `fakeip` 上游网段）。保持默认 `172.18.0.1/30` 与 `fdfe:dcba:9876::1/126` 即可避开常见的 `198.18.0.1/16` Fake-IP 池。
- **旁路由局域网 DNS 劫持**：在路由器或旁路由模式下，局域网设备将 DNS 指向网关本机地址时也会被正常劫持，同时不会向公网 WAN 侧暴露 DNS 服务。

### 使用规则集动态分流 (`route-address-set` / `route-exclude-address-set`)

除了在 `route-address` / `route-exclude-address` 中手动填写静态 CIDR 列表外，`auto-redirect` 还支持直接引用 `rule-providers` 中的 **`behavior: ipcidr`** 规则集，并在规则集更新时自动热刷新生效：

- 当 `route-address` 与 `route-address-set` **均为空**时：除排除网段及保留地址外，所有流量都会被接管。
- 当**任意一项非空**时：**仅命中**指定网段或集合、且未被排除的流量会被接管，其余流量直接旁路放行。

```yaml
rule-providers:
  cn-ip:
    type: http
    behavior: ipcidr
    format: mrs
    url: "https://github.com/DustinWin/ruleset_geodata/releases/download/mihomo-ruleset/cn_ip.mrs"
    path: ./rules/cn-ip.mrs
    interval: 86400

tun:
  enable: true
  stack: smoltcp
  device: "tun0"
  auto-route: true
  auto-redirect: true
  auto-detect-interface: true
  dns-hijack: true
  route-exclude-address:
    - "192.168.0.0/16"
    - "10.0.0.0/8"
  route-exclude-address-set:
    - "cn-ip"                  # 命中规则集的目标直接绕过代理直连
```

---

## 枚举类配置全集说明

### `stack` (网络协议栈实现)

| 可选枚举值 | 兼容别名 | 说明 |
| :--- | :--- | :--- |
| **`smoltcp`** (默认) | `gvisor` | **纯用户态网络协议栈**。基于 Rust `smoltcp` 库独立维护 TCP 连接与重组，具备优秀的稳定性、沙盒隔离性与跨平台一致性。未配置 `stack` 时默认生效；`gvisor`（不区分大小写）作为兼容别名同样使用此模式。 |
| **`system`** / **`mixed`** (已废弃) | 无 | **兼容回退值**。旧配置中的 `system`、`mixed` 以及其他未支持的值在启动时会输出警告日志，并自动使用 `smoltcp` 协议栈。 |
