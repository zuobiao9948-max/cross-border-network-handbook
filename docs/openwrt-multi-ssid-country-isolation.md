# OpenWrt Multi-SSID Country Isolation & TikTok Matrix Routing Guide (OpenWrt 软路由多 Wi-Fi 国家隔离与 TikTok 矩阵分流清单)

面向跨境电商工作室、多国 TikTok 运营团队与出海直播间的 **OpenWrt 软路由多 SSID（一 Wi-Fi 一国家专网）物理隔离标准化部署与防泄漏自查手册**。

> 完整原理拆解与实战案例见主站文章：[OpenWrt 软路由多 Wi-Fi SSID 国家隔离实操：一台路由器分出美区/英区/东南亚专网，手机连 Wi-Fi 直接跑 TikTok（LGG CHINA）](https://lggchina.com/openwrt-multi-ssid-country-isolation-guide-2026/)

---

## 1. 多国家矩阵 Wi-Fi 子网规划参考表

推荐通过“独立网桥/VLAN 接口 + 独立子网 + 独立出口策略”实现防呆隔离，避免手机端因开启随机 MAC 地址或安装代理客户端导致的断连泄漏：

| 无线 SSID 名称 | 对应接口与网段 | 绑定出口策略 | 隔离与安全规则 |
| :--- | :--- | :--- | :--- |
| **`Studio-Office`** | `br-lan` (`192.168.1.0/24`) | 国内直连 + 常规办公分流 | 日常传国内文件、剪辑电脑使用，不占用跨境静态 IP 带宽 |
| **`Studio-US`** | `br-us` (`192.168.10.0/24`) | 美西优化中转 + 美国双 ISP 静态住宅 | 禁 IPv6 下发、禁跨区互访、强制走纯净远程 DNS |
| **`Studio-UK`** | `br-uk` (`192.168.20.0/24`) | 优化中转 + 英国原生静态 ISP | 禁 IPv6 下发、禁跨区互访、仅英区手机保存密码 |
| **`Studio-SEA`** | `br-sea` (`192.168.30.0/24`) | 新加坡/马来/泰区本土静态 IP | 禁 IPv6 下发、禁跨区互访、适配东南亚小店/TK 矩阵 |

---

## 2. 部署与上线前 6 步核验清单

- [ ] **第 1 步（无线频段与设备选型）**：优先使用支持 Multi-SSID / VLAN 的企业级 AP 或刷好 OpenWrt 的 Wi-Fi 6 路由作为 AP；专网建议统一跑在 **5GHz 频段**，减少无线信道干扰与直播卡顿；
- [ ] **第 2 步（独立接口与 DHCP 隔离）**：在 OpenWrt 创建 `br-us`、`br-uk`、`br-sea` 独立接口并分别配置独立 DHCP 地址池，关闭接口下 `DHCPv6 服务` 与 `RA 通告`；
- [ ] **第 3 步（防火墙跨网段阻断）**：为每个国家接口建立独立防火墙区域（Zone），允许转发至 `WAN` 区域，但**严格禁止国家区域之间互相转发流量（避免局域网设备扫描关联）**；
- [ ] **第 4 步（核心策略路由按源网段分流）**：在 Mihomo / PassWall2 / Sing-box 中按源 IP 网段（`192.168.10.0/24`、`192.168.20.0/24`）匹配各自对应的静态住宅落地节点，严禁启用自动延迟测速切换；
- [ ] **第 5 步（手机端“零代理+单 Wi-Fi”防呆）**：运营手机卸载所有代理客户端，并在系统 Wi-Fi 设置中仅保存对应国家专网密码（忽略 `Studio-Office` 及其他国家信号）；
- [ ] **第 6 步（真机连接后上线体检）**：手机连入对应国家 SSID 后，访问 `lggchina.com` 控制台检测出口国家、ASN 类型、欺诈分及 WebRTC / DNS / IPv6 泄漏，全绿后再登录 TikTok 或开播。

---

## 3. 常用核心分流规则片段参考（Mihomo 源网段路由示例）

```yaml
rules:
  # 按独立 Wi-Fi 子网强制指定国家静态出口
  - SRC-IP-CIDR,192.168.10.0/24,US-DualISP-Exit
  - SRC-IP-CIDR,192.168.20.0/24,UK-Residential-Exit
  - SRC-IP-CIDR,192.168.30.0/24,SEA-Static-Exit
  # 屏蔽 QUIC/HTTP3 UDP 443，防止部分 App 绕过 TCP 规则或丢包卡顿
  - AND,((NETWORK,udp),(DST-PORT,443)),REJECT
```

---

## 4. 配套工具与一站式技术交付

- **IP 纯净度 / ASN / 防泄漏检测台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **软路由多 SSID 隔离与专网交付（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299–¥799）**：https://lggchina.com/services-2/
- **多国家带货短视频批量脚本与提示词工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
