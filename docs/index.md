---
layout: home

hero:
  name: "Clash-rs"
  text: "Clash-rs 使用与配置手册"
  tagline: "按网站和应用选择代理，支持多种节点协议、自动切换与透明代理"
  image:
    src: /logo.svg
    alt: Clash-rs Logo
  actions:
    - theme: brand
      text: 快速开始起步 🚀
      link: /guide/getting-started
    - theme: alt
      text: 配置参数速查 ⚙️
      link: /configuration/overview
    - theme: alt
      text: eBPF 透明代理 ⚡
      link: /configuration/ebpf
    - theme: alt
      text: 更灵活的DNS ⚡
      link: /configuration/dns2

features:
  - icon: 🚀
    title: ECMP 源端口优选
    details: 自动探测 TCP / QUIC 出站低延迟源端口并维护优选端口池，命中更优 ECMP 骨干路径，降低跨境延迟。
    link: /configuration/ecmp
  - icon: ⚡
    title: Linux 透明代理加速
    details: 在 Linux 上接管应用流量，并加速符合直连规则的连接。
  - icon: 🎮
    title: FullCone NAT 支持
    details: 支持 FullCone NAT，显著改善联机游戏、P2P 下载与实时语音通信体验。
    link: /configuration/fullcone
  - icon: 🎯
    title: 灵活的 DNS 分流
    details: 按域名和解析结果选择 DNS 服务，也可让 DNS 查询经过指定代理。
    link: /configuration/dns2
  - icon: 🌐
    title: TUN 透明代理
    details: 接管设备的网络流量，无需逐个应用设置代理；按操作系统配置虚拟网卡和路由。
    link: /configuration/tun
  - icon: 📦
    title: 现代协议与订阅生态
    details: 支持 Shadowsocks、AnyTLS、Hysteria2、TUIC、VLESS、VMess、Trojan 等节点，以及 VLESS 的 REALITY、Encryption 和 XHTTP；可自动更新节点订阅与规则。
---

<style>
:root {
  --vp-home-hero-image-filter: drop-shadow(0 0 40px rgba(230, 81, 0, 0.4));
}
</style>
