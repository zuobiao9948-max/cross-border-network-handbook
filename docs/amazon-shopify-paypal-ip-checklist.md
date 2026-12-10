# Amazon, Shopify & PayPal Clean Static IP Anti-Association Checklist (亚马逊/独立站与 PayPal 收款防关联体检清单)

面向亚马逊、Shopify 独立站、Etsy 卖家及 PayPal / Stripe 收款账号的 **固定纯净静态 IP 与防关联安全自查手册**。

> 完整避坑解析与团队隔离方案见：[亚马逊 / Shopify 独立站店铺防关联与 PayPal 收款网络怎么搭（LGG CHINA）](https://lggchina.com/amazon-shopify-paypal-clean-ip-anti-association-2026/)

---

## 1. 登录店铺/收款号前 5 项必查红线

| 检查项 | 合格标准 | 常见翻车原因 |
| :--- | :--- | :--- |
| **出口 IP 属性** | 独享静态 `ISP` 或 `Residential`，欺诈分 `< 15` | 贪便宜使用共享机场或机房 `Hosting` IP 触发二审/冻结 |
| **出口长期固定** | 一套主体店铺与对应 PayPal 长期绑定同一干净 IP | 频繁切换国家/城市触发账户被盗风控 |
| **IPv6 彻底阻断** | 未暴露国内 `240e:` / `2408:` / `2409:` IPv6 前缀 | 客户端漏管 IPv6 导致双栈地理分裂 |
| **指纹与 DNS 一致** | 独立指纹浏览器窗口，时区/语言/DNS 与出口城市 100% 匹配 | 浏览器漏 WebRTC 或普通 Chrome 多开串号 |
| **多主体物理隔离** | 不同营业执照/主体使用完全独立 IP 与硬件/指纹环境 | 员工临时用手机热点或共用路由导致关联封店 |

---

## 2. 常见跨境电商网络架构对比

- **单人 1–5 店铺**：`指纹浏览器（独立窗口） + 独享静态 ISP 代理 + 关闭系统 IPv6`
- **多工位工作室 / 店铺 + 直播并行**：`OpenWrt 软路由网关隔离（按工位/设备 MAC 绑定独立静态出口） + 美西优化线路中转（CN2 GIA / 9929 / CMIN2）`

---

## 3. 在线体检工具与一对一部署入口

- **IP 纯净度 / IPv6 / DNS 泄漏一键检测台**：[LGG CHINA（lggchina.com）](https://lggchina.com/)
- **直连 / 直播级 / 工作室软路由一对一交付**（¥128–¥799 透明报价）：https://lggchina.com/services-2/
- **店铺白底图转带货短视频 AI 工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
