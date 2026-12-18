# Etsy, Temu Local & eBay New Store Anti-Suspension Network Checklist (Etsy / Temu 本土店 / eBay 防秒封环境清单)

面向跨境高风控本土店卖家（**Etsy、Temu 美区/欧区本土店、eBay 卖家号**）的 **静态双 ISP 住宅 IP、WebRTC/IPv6 防泄漏、时区语言对齐与多店防关联网络自查清单**。

> 完整踩坑拆解与原理解析见主站文章：[Etsy / Temu 本土店 / eBay 新店一开就秒封（Suspended）？真实原因不是资料，是住宅 IP、WebRTC 与时区环境没对齐（LGG CHINA）](https://lggchina.com/etsy-temu-ebay-new-store-anti-suspension-2026/)

---

## 1. 高风控开店网络方案横向对比

| 网络与环境方案 | 开店存活率 | WebRTC / IPv6 防泄漏能力 | 多店隔离度 | 适用建议 |
| :--- | :--- | :--- | :--- | :--- |
| **普通共享节点 / 机场** | **极低**（注册即秒封） | 极差（DNS 抢答 + IPv6 裸奔） | 零隔离 | **开店绝对禁用** |
| **普通机房 VPS / 公共云桌面** | **低**（机房 `Hosting` ASN 易标红） | 一般 | 中等 | **不建议绑定高风控本土店** |
| **指纹浏览器 + 独享静态双 ISP 住宅 IP** | **高**（本土运营商 `ISP`/`Residential`） | 较强（需严禁 WebRTC 与本机 IPv6） | **高**（一店一指纹 + 一独立 IP） | **1–3 店个人卖家首选** |
| **OpenWrt 软路由硬隔离 + 美西优化中转 + 双 ISP 落地** | **极高**（底层切断 IPv6 与 DNS 泄漏） | **极强（全设备底层锁死）** | **极高**（按网口/Wi-Fi SSID 隔离） | **多店工作室团队长期稳跑首选** |

---

## 2. 本土店注册与冷启动防秒封 5 步自查清单

- [ ] **第 1 步（选对纯净落地与优化中转）**：弃用动态轮换代理与普通机房 IP，采用 **美西 CN2 GIA / 9929 优化线路中转 + 独享静态双 ISP 住宅 IP 落地**，做到严格一店一 IP，不与刷视频小号混用；
- [ ] **第 2 步（上线前 30 秒全绿体检）**：在 [LGG CHINA 控制台](https://lggchina.com/) 左侧 `WEB 查询工具` 核验出口 ASN 为本土运营商（`ISP` / `Residential`），欺诈分低，且 **IPv6、DNS、WebRTC 全绿无国内泄漏**；
- [ ] **第 3 步（时区、语言与账单对齐）**：确认浏览器时区、系统语言（如美区 `en-US`）与出口 IP 所在州/城市时区一致，避免“美西资料 + 美东 IP + 北京时间”冲突；
- [ ] **第 4 步（多店软路由物理隔离 + 正常预热）**：多店团队通过 **OpenWrt 软路由** 将店铺专网与国内 ERP（店小秘、领星、1688）直连完全分开；新环境先做 2–3 天正常浏览预热再提交开店与绑卡；
- [ ] **第 5 步（本地工作台批量准备店铺展示视频）**：产品主图视频和实拍分镜制作留在国内直连通道完成，通过 **LGG CHINA AIGC 超级编导工作台（`ll.lggchina.com`）** 批量生成英文剧本与 Seedance / 可灵视频提示词，本地出片后再由干净店铺环境安静上传。

---

## 3. 配套工具与企业级技术交付

- **出口纯净度与 WebRTC/IPv6 防泄漏检测台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **跨境本土店网络隔离与专线交付（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299/¥599/¥799）**：https://lggchina.com/services-2/
- **本地直连秒开的跨境电商短视频分镜与 AI 出片工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
