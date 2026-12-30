# WebRTC, Timezone & Language Leak Remediation Checklist (WebRTC 泄密与时区语言穿帮清零清单)

面向跨境电商（Amazon / TikTok Shop / Shopify / PayPal）与海外 AI（Claude / ChatGPT）运营团队的 **环境防穿帮自检清单**：解决“已经购买独享双 ISP 静态住宅 IP，但 Whoer / BrowserScan 仍提示 `WebRTC Leak`、`Timezone Mismatch` 或浏览器语言/同步串联穿帮”的隐蔽风控痛点。

> 完整原理拆解与实操步骤见主站文章：[挂着美国双 ISP 静态住宅 IP，为什么 Whoer / BrowserScan 还是标红提示“WebRTC 暴露内网 IP / 时区语言撕裂”？跨境卖家与海外 AI 账号防穿帮 4 步清零实操（2026）](https://lggchina.com/webrtc-timezone-language-leak-whoer-browserscan-fix-2026/)

---

## 1. 常见 4 大环境穿帮项与风控影响对照表

| 穿帮检测项 | 实际泄露内容 | 为什么只换静态 IP 没用 | 高危受灾平台 |
| :--- | :--- | :--- | :--- |
| **WebRTC 穿透** | 暴露电脑真实局域网 IP（`192.168.x.x`）或真实公网 IP | 普通代理规则拦不住浏览器 UDP/STUN 直连探测 | **Amazon / Etsy / TikTok Shop / PayPal / Stripe** |
| **时区撕裂** | IP 在美国洛杉矶（UTC-8），系统时间仍为北京时间（UTC+8） | 代理本身不会自动同步修改本地设备系统时区 | **全平台**（Whoer 扣 20–30 分、AI 秒弹验证） |
| **语言与字体库穿帮** | `Accept-Language` 首选 `zh-CN` 或混杂中文日常扩展 | 本地主力 Chrome 直接挂代理登外网号导致特征暴露 | **Google Ads / Meta BM / Claude / ChatGPT** |
| **Chrome 云同步串联** | 多窗口/多电脑登录同一 Google 账号同步 Cookie 与密码 | 跨设备云同步直接将不同 IP 的店铺关联到同一主体 | **Amazon 多店 / Shopify / TikTok Shop 矩阵** |

---

## 2. 将 Whoer / BrowserScan 做到全绿的 4 步 Checklist

- [ ] **第 1 步（正确配置 WebRTC 与环境隔离）**：指纹浏览器内将 WebRTC 明确设为 **“替换（Replace）”**（切忌直接选“真实”，也避免粗暴全禁用引发机器人误判），并开启“基于 IP 自动匹配时区/地理位置”；登 AI 或独立站严禁使用日常登录国内服务的 Chrome 同步账号；
- [ ] **第 2 步（城市级精准对齐时区与语言）**：严格按静态住宅 IP 所属城市对齐时区（洛杉矶对 `America/Los_Angeles`，纽约/阿什本对 `America/New_York`），手机端关闭自动时区并锁定英文系统与目标区时区；
- [ ] **第 3 步（OpenWrt 软路由底层防漏流接管）**：在软路由网关层关闭全局 IPv6、锁死 DNS 同地解析并拦截未经代理的 UDP 直连流量，运营设备端不装多余代理客户端，避免本地 TUN 模式与指纹浏览器代理打架导致 WebRTC 穿帮；
- [ ] **第 4 步（重度 AIGC 出片走国内宽带直连分流）**：所有电商白底图换场景、爆款拆解与 **Seedance / 可灵** 批量短视频生产全部放在国内直连的 **LGG CHINA AIGC 超级编导工作台（`ll.lggchina.com`）** 完成，开工前在 [LGG CHINA 控制台（lggchina.com）](https://lggchina.com/) 左侧 `WEB 查询工具` 核验出口全绿再上号。

---

## 3. 配套检测与一站式干净隔离交付

- **静态住宅 IP 与 WebRTC / DNS 防泄漏自检台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **独享美西优化直连 / 直播专线 / OpenWrt 硬件交付（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299/¥599/¥799）**：https://lggchina.com/services-2/
- **国内宽带直连秒开、不干扰海外指纹环境的 AIGC 工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
