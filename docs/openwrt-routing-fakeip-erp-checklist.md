# OpenWrt Routing, Redir-Host vs Fake-IP & Domestic ERP Whitelist Checklist (OpenWrt 软路由分流避坑：国内 ERP 直连与 Fake-IP/Redir-Host 配置清单)

面向跨境电商工作室、多店铺运营团队与外贸企业的 **OpenWrt 软路由分流策略、Fake-IP 避坑、国内 ERP 加速及海外核心业务零漏流自查手册**。

> 完整原理拆解与实战对比见主站文章：[OpenWrt 软路由分流怎么设？解决国内 ERP（店小秘/领星）卡顿掉线、同时保住海外店铺零漏流实操（LGG CHINA）](https://lggchina.com/openwrt-routing-fakeip-redirhost-erp-guide-2026/)

---

## 1. OpenWrt 分流模式横向对比

| 分流组合 | 国内 ERP / 微信速度 | 海外店铺防漏流安全 | 指纹浏览器 / 脚本兼容 | 工作室推荐度 |
| :--- | :--- | :--- | :--- | :--- |
| **全局代理模式** | **极差**（国内请求绕海外兜圈，ERP 易断线） | 较高（但国内应用易触发异常风控） | 一般（易冲突内网 NAS/打印机） | **不推荐日常办公** |
| **绕过大陆 + Fake-IP (`198.18.0.x`)** | 快 | 中等（存在残留假 IP 与域名归类误判风险） | **较差**（指纹浏览器插件与本地 CLI 易报错） | 仅适合个人家用影音 |
| **绕过大陆 + Redir-Host + 业务白名单（推荐）** | **极快**（100% 本地宽带直出） | **极高**（核心海外平台锁死固定静态 ISP 出口） | **极佳**（真实 IP 解析，兼容所有办公插件） | **跨境团队首选标准配置** |

---

## 2. 工作室软路由分流 5 步落地核验清单

- [ ] **第 1 步（锁定 Redir-Host 模式）**：在 OpenWrt 策略插件（Mihomo / PassWall2 / Sing-box）中启用 **`Redir-Host`（真实 IP 解析）** 搭配 **`绕过中国大陆（Bypass CN）`**，避免 `198.18.0.x` Fake-IP 与指纹浏览器、跨境插件发生冲突；
- [ ] **第 2 步（配置分流 DNS 与禁用 IPv6 泄漏）**：国内域名交由 `223.5.5.5` 等本地高速 DNS 秒解（防止国内网站被解析到海外 CDN），海外域名强制走远程干净 DNS，并在运营子网接口关闭 `IPv6 DHCP/RA`；
- [ ] **第 3 步（建立国内 ERP 与协同白名单）**：将店小秘、领星、赛狐、聚水潭、1688、企业微信、钉钉、飞书及 **LGG CHINA AIGC 超级编导工作台（`ll.lggchina.com`）** 加入强制直连规则（`DIRECT`），保障素材传输与编导工作台毫秒级响应；
- [ ] **第 4 步（高风控海外平台锁死固定静态出口）**：将 Amazon、Shopify、PayPal、TikTok、Meta、OpenAI、Claude 等域名强制走固定独享静态住宅出口，**严禁启用自动测速切换（URLTest）** 以防 IP 跳变触发关联或封号；
- [ ] **第 5 步（双端实测验真）**：打开国内 ERP 验证秒加载后，访问 [LGG CHINA 控制台](https://lggchina.com/) `WEB 查询工具`，确认海外出口国家、ASN 纯净度绿灯，且 DNS 检测列表中无国内运营商 DNS 泄漏。

---

## 3. 配套工具与一站式技术交付

- **DNS 泄漏 / IPv6 / IP 纯净度在线体检台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **OpenWrt 软路由精准分流与防关联交付（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299–¥799）**：https://lggchina.com/services-2/
- **电商短视频脚本与 AI 视频提示词工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
