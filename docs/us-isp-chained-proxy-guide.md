# US Dual-ISP Residential VPS + CN2 GIA / 9929 Chained Proxy Guide (美西优化线路中转 + 美国双 ISP 住宅 IP 链式落地配置清单)

面向跨境电商、TikTok 直播及海外 AI 重度用户的 **“美西优化线路中转 + 美国原生双 ISP 住宅 IP 链式落地”标准化配置与排错清单**，兼顾晚高峰极速传输与高纯净度原生落地身份。

> 完整原理拆解与常见问题见主站文章：[美国双 ISP 静态住宅 VPS 直连卡成 PPT？美西 CN2 GIA / 9929 中转 + 家宽链式落地实操（LGG CHINA）](https://lggchina.com/us-isp-vps-cn2-9929-chained-proxy-guide-2026/)

---

## 1. 链式架构角色分工表

| 链路层级 | 推荐资源类型 | 核心职责 | 严禁踩坑项 |
| :--- | :--- | :--- | :--- |
| **第一跳（中转机 Relay）** | 美西洛杉矶 / 圣何塞 **CN2 GIA / 联通 9929 / 移动 CMIN2** | 解决跨太平洋晚高峰丢包与卡顿，提供稳定低抖动隧道 | 切忌用普通 163 绕路廉价机当中转，否则整条链路一起卡 |
| **第二跳（落地机 Exit）** | 美国原生 **双 ISP 静态住宅 VPS** 或 **独享静态 ISP 代理** | 提供真实本土居民/商业宽带 ASN 与低欺诈分出口身份 | 严禁将中转机本身的机房 IP 当作高风控平台最终出口 |

---

## 2. Mihomo (Clash Meta) 与 Sing-box 链式配置参考

### 方案 A：Mihomo / Clash Meta (`dialer-proxy`)

```yaml
proxies:
  # 1. 中转节点（美西 CN2 GIA / 9929）
  - name: "US-CN2-Relay"
    type: vless
    server: relay.example.com
    port: 443
    uuid: your-relay-uuid
    network: tcp
    tls: true
    servername: example.com
    reality-opts:
      public-key: your-public-key
      short-id: your-short-id
    client-fingerprint: chrome

  # 2. 落地节点（美国双 ISP 静态住宅）
  - name: "US-DualISP-Exit"
    type: socks5
    server: 198.51.100.10
    port: 10808
    username: "user"
    password: "password"
    udp: true
    dialer-proxy: "US-CN2-Relay"
```

### 方案 B：Sing-box (`detour`)

```json
{
  "outbounds": [
    {
      "tag": "us-dual-isp-exit",
      "type": "socks",
      "server": "198.51.100.10",
      "server_port": 10808,
      "username": "user",
      "password": "password",
      "detour": "us-cn2-relay"
    }
  ]
}
```

---

## 3. 上线前 4 项必检清单

- [ ] **验证最终出口身份**：在当前链式节点下访问 `curl -s https://ipinfo.io/json` 或 `ipinfo.io`，确认返回的 `ip` 为双 ISP 落地机地址且 `type` 为 `isp` / `residential`；
- [ ] **验证 UDP 转发是否连通**：测试 TikTok 短视频刷流与语音/视频通话不转圈；若使用 SOCKS5 落地不支持 UDP，建议改用原生双 ISP VPS 部署加密节点做第二跳；
- [ ] **验证远程 DNS 解析归属**：确保客户端与软路由规则开启远程 DNS 解析（防止本地 DNS 泄漏真实地理位置）；
- [ ] **验证晚高峰稳定性**：在 20:00–23:00 高峰期跑一次长连接测速，确认无明显丢包与抖动再开播或上主店。

---

## 4. 配套在线工具与技术交付

- **中转 VPS / 静态住宅 IP 筛选与在线检测台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **直连（¥128）/ 直播级部署（¥268）/ 软路由链式分流一对一交付（¥299–¥799）**：https://lggchina.com/services-2/
- **出海带货短视频脚本与分镜 AI 工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
