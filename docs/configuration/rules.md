# 分流规则 (Rules)

规则引擎（Rules）是 `clash-rs` 的核心中枢。连接建立时，流量将按照自上而下的顺序逐条遍历 `rules:` 中的规则。**一旦命中第一条规则，立即终止后续匹配**，并将流量调度给指定的出站目标（节点、策略组、`DIRECT` 或 `REJECT`）。

---

## 规则语法格式

规则的基本语法为单行逗号分隔字符串：

```yaml
rules:
  - 匹配类型,匹配参数,出站目标[,可选控制标志]
```

例如：
```yaml
rules:
  - DOMAIN-SUFFIX,google.com,PROXY
  - IP-CIDR,127.0.0.0/8,DIRECT
  - GEOIP,CN,DIRECT,no-resolve
  - MATCH,FINAL-GROUP
```

---

## 所有规则匹配类型详解

### 1. 域名匹配类型

| 规则类型 | 示例 | 匹配说明 |
| :--- | :--- | :--- |
| `DOMAIN` | `DOMAIN,v2ex.com,PROXY` | 仅严格精确匹配该域名，不包含子域名 |
| `DOMAIN-SUFFIX` | `DOMAIN-SUFFIX,youtube.com,PROXY` | 后缀匹配，匹配该域名及其所有子域名（如 `m.youtube.com`） |
| `DOMAIN-KEYWORD`| `DOMAIN-KEYWORD,google,PROXY` | 关键字匹配，域名包含该字符串即命中 |
| `DOMAIN-WILDCARD`| `DOMAIN-WILDCARD,cdn?.*.example.net,PROXY` | 通配符匹配（ASCII 大小写不敏感）：`?` 匹配任意单个字节，`*` 匹配任意长度字符且可跨多级域名标签（如 `*.example.com` 匹配 `a.b.example.com`，但不匹配裸域名 `example.com`）；参数不可为空 |
| `DOMAIN-REGEX`  | `DOMAIN-REGEX,^.*\.apple\.com$,DIRECT` | 正则表达式匹配 |
| `GEOSITE`       | `GEOSITE,category-ads-all,REJECT` | 匹配 `geosite.dat` 域名集合（*兼容遗留，⚠️ **必须显式配置 `geosite` 文件路径**，否则启动/初始化直接报错*） |

::: danger ⚠️ 重要前提：GEO / ASN 相关规则必须显式配置数据文件路径
`clash-rs` **不会**默认内置或自动启用全量地理数据库！

如果你在分流规则中使用了 `GEOSITE`、`GEOIP` 或 `IP-ASN`，**必须在配置文件顶层显式声明对应的数据文件路径**（详见 [缓存与geo数据](/configuration/profile-and-databases)）；若本地工作目录下不存在对应文件，核心会在启动时尝试从对应的 `*-download-url`（或内置默认地址）下载，下载或解码失败同样会导致启动报错：
- **`GEOSITE` 规则**：必须显式配置 `geosite: geosite.dat`（推荐同时配置 `geosite-download-url`）。**若未配置 `geosite`，路由或规则集初始化阶段会直接报错并拒绝启动！**
- **`GEOIP` 规则**：必须显式配置 `mmdb: Country.mmdb`（推荐同时配置 `mmdb-download-url`）。**若未配置 `mmdb`，启动不会报错，但运行时该规则会永远判定为不匹配并打印警告！**
- **`IP-ASN` 规则**：必须显式配置 `asn-mmdb: Country-asn.mmdb`（推荐同时配置 `asn-mmdb-download-url`）。**若未配置 `asn-mmdb`，无论 `IP-ASN` 出现在主规则、复合逻辑规则还是 `classical` 规则集中，配置校验或规则集加载阶段都将直接报错并拒绝启动！**

> 💡 **首选替代方案**：强烈推荐使用 **[`RULE-SET`](/configuration/rule-providers)** 配合 **MRS 二进制规则集**（来自 [DustinWin/ruleset_geodata](https://github.com/DustinWin/ruleset_geodata/releases#release-mihomo-ruleset)），由提供者自行按需静默拉取，无需挂载数十 MB 的全量数据库，零心智负担！
:::

::: tip no-resolve 标志的作用
当一条规则为 IP 类规则（如 `IP-CIDR`、`GEOIP`、`IP-ASN` 或包含 IP 类规则的 `RULE-SET`）时，若客户端发起的是域名请求，`clash-rs` 默认会发起一次 DNS 查询获取其真实 IP 以便进行匹配。
若在末尾附加 `,no-resolve`（如 `RULE-SET,cn-ip,DIRECT,no-resolve` 或 `IP-ASN,13335,DIRECT,no-resolve`），则告诉核心：**若当前请求只有域名且尚未解析出目标 IP，直接跳过此规则，绝不触发 DNS 解析**；若前序规则已完成解析或连接目标本身就是 IP，则会直接复用已有 IP 进行匹配。这对于防止 DNS 污染和提升性能非常关键。
:::

---

### 2. IP 与地理位置类型

| 规则类型 | 示例 | 说明 |
| :--- | :--- | :--- |
| `IP-CIDR` | `IP-CIDR,192.168.0.0/16,DIRECT` | 目标 IPv4 掩码网段匹配（支持 `,no-resolve`） |
| `IP-CIDR6` | `IP-CIDR6,2001:db8::/32,DIRECT` | 目标 IPv6 掩码网段匹配（别名 `IP-CIDR`，支持 `,no-resolve`） |
| `IP-ASN` | `IP-ASN,13335,DIRECT,no-resolve` | 基于 MaxMind ASN MMDB 匹配目标 IP（IPv4/IPv6）归属自治系统号（ASN），参数须为正整数（`1`～`4294967295`，不带 `AS` 前缀），支持 `,no-resolve`；同一次连接内多条 `IP-ASN` 规则与统计面板共享单次查库结果（*⚠️ **必须显式配置 `asn-mmdb`**，否则配置加载直接报错*） |
| `GEOIP` | `GEOIP,CN,DIRECT` | 基于 MaxMind MMDB 匹配目标 IP 归属国（支持 `,no-resolve`；*⚠️ **必须显式配置 `mmdb`**，否则运行时永远不匹配并打印警告；建议改用 `RULE-SET` 配合 MRS*） |

---

### 3. 网络协议、源地址与端口类型

| 规则类型 | 示例 | 说明 |
| :--- | :--- | :--- |
| `NETWORK` | `NETWORK,UDP,PROXY` | 匹配底层网络传输协议，可选 `TCP` 或 `UDP`（大小写不敏感） |
| `SRC-IP-CIDR` | `SRC-IP-CIDR,192.168.1.50/32,PROXY` | 匹配发起请求的客户端局域网源 IP（支持 `,no-resolve`） |
| `SRC-PORT` | `SRC-PORT,1234,DIRECT` | 匹配发起请求的源端口 |
| `DST-PORT` | `DST-PORT,80,DIRECT` | 匹配访问的目标端口（如 `443` 或 `80`） |

---

### 4. 本地进程类型

| 规则类型 | 示例 | 说明 |
| :--- | :--- | :--- |
| `PROCESS-NAME` | `PROCESS-NAME,Telegram.exe,PROXY` | 匹配发起网络连接的本地进程主程序名称 |
| `PROCESS-PATH` | `PROCESS-PATH,/usr/bin/curl,DIRECT` | 匹配发起连接的本地程序完整路径 |

---

### 5. 规则集与最终兜底

| 规则类型 | 示例 | 说明 |
| :--- | :--- | :--- |
| `RULE-SET` <br>*(官方首推)* | `RULE-SET,cn-domain,DIRECT` | **首选分流方式**。引用 [rule-providers](/configuration/rule-providers) 声明的高性能二进制（MRS）或 YAML 规则集（支持 `,no-resolve`） |
| `MATCH` | `MATCH,FINAL` | **全局最终兜底规则**。若前面所有规则均未命中，流量一律走此规则 |

---

## 复合逻辑规则 (`AND`, `OR`, `NOT`) ⚡

`clash-rs` 支持对基础规则进行布尔逻辑组合，支持 `AND`（且）、`OR`（或）、`NOT`（非）以及任意层级的深度嵌套：

### 语法结构

```yaml
- 操作符,((子规则1),(子规则2),...),目标策略
```

- **`AND`**：括号内的所有子规则必须**同时命中**，才导向目标策略。
- **`OR`**：括号内的子规则只要有**任意一条命中**，即导向目标策略。
- **`NOT`**：括号内的子规则**未命中**时，才导向目标策略。

### 实战示例

```yaml
rules:
  # 示例 1：仅将百度的 UDP 流量导向 DIRECT（例如仅针对特定服务的 QUIC 流量特殊处理）
  - AND,((DOMAIN,baidu.com),(NETWORK,UDP)),DIRECT

  # 示例 2：当流量为 UDP 或访问目标域名为 example.com 时，均调度至 PROXY
  - OR,((NETWORK,UDP),(DOMAIN,example.com)),PROXY

  # 示例 3：除了特定域名外，其余流量导向特定代理组
  - NOT,((DOMAIN,baidu.com)),PROXY

  # 示例 4：多层复杂嵌套 — 访问 example.com 且（来源是特定局域网 IP 或特定源端口）时直连
  - AND,((DOMAIN,example.com),(OR,((SRC-IP-CIDR,192.168.0.0/16),(SRC-PORT,7777)))),DIRECT

  # 示例 5：结合通配符域名与目标 ASN（需配置 asn-mmdb）
  - AND,((DOMAIN-WILDCARD,*.example.com),(IP-ASN,13335,no-resolve)),DIRECT
```

---

## 现代推荐分流示范 (基于 RULE-SET + MRS)

::: tip 告别全量 GeoData，按需引入二进制规则集
以下示例采用 `RULE-SET` 配合 MRS 二进制规则文件（可从 [DustinWin/ruleset_geodata](https://github.com/DustinWin/ruleset_geodata/releases#release-mihomo-ruleset) 按需引入），无需下载数十 MB 的全量数据库，内存极小，毫秒级快速匹配：
:::

```yaml
rules:
  # 1. 拦截广告与恶意流量（MRS 域名规则）
  - RULE-SET,adblock,REJECT

  # 2. 局域网与私有 IP 直连
  - IP-CIDR,127.0.0.0/8,DIRECT
  - IP-CIDR,172.16.0.0/12,DIRECT
  - IP-CIDR,192.168.0.0/16,DIRECT
  - IP-CIDR,10.0.0.0/8,DIRECT

  # 3. 常见需要走代理的平台（MRS 规则或后缀）
  - RULE-SET,google,PROXY
  - DOMAIN-SUFFIX,github.com,PROXY
  - DOMAIN-KEYWORD,twitter,PROXY
  - RULE-SET,telegram-ip,PROXY,no-resolve

  # 4. 国内常用服务与 IP 直连（MRS 规则集，使用 no-resolve 避免多余 DNS 解析）
  - RULE-SET,cn-domain,DIRECT
  - RULE-SET,cn-ip,DIRECT,no-resolve

  # 5. 最终兜底
  - MATCH,PROXY
```
