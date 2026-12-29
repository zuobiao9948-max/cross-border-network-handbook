# Clash / OpenWrt URL-Test IP Drift & Static Lock Guide (自动选择/负载均衡导致 IP 漂移封号与静态锁线清单)

面向跨境电商、海外 AI（Claude / ChatGPT）与 TikTok 矩阵团队的 **会话连续性与静态锁线防封清单**：解决“明明买了高价独享静态住宅 IP，却因为在客户端或 OpenWrt 中开启 `url-test`（自动测速切换）、`load-balance`（负载均衡）或 `fallback`（故障转移），导致会话中途 IP 暗中漂移并触发风控封号”的常见隐蔽痛点。

> 完整原理拆解与实战配置细节见主站文章：[为什么挂着美国住宅 IP 还是秒封？Clash / OpenWrt 开启“自动选择/负载均衡”导致 IP 漂移的致命坑与静态锁线实操（2026）](https://lggchina.com/clash-openwrt-url-test-load-balance-ip-drift-anti-ban-2026/)

---

## 1. 常见策略组模式对跨境账号风控的影响对照表

| 策略组模式 | 后台流量行为 | 会话连续性风险 | 高危翻车场景 |
| :--- | :--- | :--- | :--- |
| **`url-test`（自动选择）** | 定时测速并无感切换到延迟最低的节点 | **极高**（会话中途静默换 IP） | **Claude / ChatGPT Team / Stripe / PayPal** 触发异常禁用 |
| **`load-balance`（负载均衡）** | 同网页接口、图片与验证请求轮询走不同出口 | **极高**（单次登录出现多个 IP） | **Amazon / Shopify / TikTok Shop / Meta Ads** 批量风控 |
| **`fallback`（故障转移）** | 主线短暂丢包即切往备用机房/异地节点 | **高**（干净住宅 IP 瞬间变机房 IP） | **TikTok 直播 / WhatsApp / Gmail / Apple ID** 异常锁死 |
| **Static Lock（`select` 硬锁单线）** | 业务组死绑唯一一条独享静态住宅落地，绝不异地乱切 | **极低**（IP / ASN / 时区 24h 恒定） | **跨境店铺、金融收款、矩阵起号唯一推荐配置** |

---

## 2. 彻底锁死静态住宅出口的 4 步 Checklist

- [ ] **第 1 步（清零自动切线策略组）**：将业务对应的策略组类型从 `url-test` / `fallback` / `load-balance` 全部改为手动单选 `select`，组内只保留 **1 条已验真的独享双 ISP 静态住宅节点**，严禁混入公共备用节点；
- [ ] **第 2 步（OpenWrt 网口 / 多 SSID 物理焊死出口）**：在软路由上拆出独立有线网口或独立 Wi-Fi（如 `US-Shop`、`TK-Live`），每个分区死绑一条固定静态住宅线，运营终端无代理面板、零手滑切换可能，同时关闭手机 Wi-Fi 助理防止蜂窝流量回落泄漏；
- [ ] **第 3 步（重度 AIGC 出片走国内宽带直连分流）**：电商白底图换场景、爆款拆解与 **Seedance / 可灵** 批量视频生成全部切到**国内宽带直连**打开 **LGG CHINA AIGC 超级编导工作台（`ll.lggchina.com`）** 跑完，避免大文件传输挤堵住宅通道引发切线冲动；
- [ ] **第 4 步（每日开工前 20 秒出口一致性复核）**：上线前打开 [LGG CHINA 控制台（lggchina.com）](https://lggchina.com/) 左侧 `WEB 查询工具`，确认公网 IPv4、ASN、城市与昨日完全一致，且 **IPv6、DNS 与 WebRTC** 全绿无泄漏。

---

## 3. 配套检测与一站式干净隔离交付

- **静态住宅 IP 稳定性与防泄漏自检台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **静态锁线独享住宅 / 直播专线 / OpenWrt 硬件交付（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299/¥599/¥799）**：https://lggchina.com/services-2/
- **国内宽带直连秒开、不占住宅通道带宽的电商 AIGC 工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)