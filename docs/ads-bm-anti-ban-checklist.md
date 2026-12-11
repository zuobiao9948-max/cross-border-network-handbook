# Google Ads & Meta BM Anti-Ban Network & Isolation Checklist (Google Ads 与 Meta BM 广告户防封与投流网络自查清单)

面向 Shopify 独立站卖家、跨境电商投手及出海品牌营销团队的 **Google Ads（防规避系统封号）与 Meta Business Manager（防绑卡死户/关联停用）投流网络环境自查手册**。

> 完整对比与实操拆解见主站文章：[Google Ads 规避系统、Meta BM 广告户一绑卡就封？独立站投流干净网络与防关联实操（LGG CHINA）](https://lggchina.com/google-ads-meta-bm-anti-ban-network-guide-2026/)

---

## 1. 投流广告户 4 项对齐防封核验表

在开户、授权 BM 资产或绑定扣款信用卡之前，先核对以下 4 项是否完全对齐：

| 核验项 | 合规要求 | 高危翻车行为 |
| :--- | :--- | :--- |
| **网络出口类型** | 独享静态住宅 IP / 原生双 ISP 出口（`Type: ISP/Residential`） | 使用万人共享机场、低价超售机房（`Hosting`）IP |
| **环境与指纹隔离** | 一户一独立指纹窗口 + 一固定静态 IP，禁 WebRTC | 多广告户共用同一浏览器，或死户清 Cookie 后直接登新户 |
| **DNS 与 IPv6 防漏** | 出口 DNS 与 IP 所在国家一致，彻底阻断国内 IPv6 广播 | 挂了海外代理但设备仍透传运营商 `240e:`/`2408:` IPv6 |
| **账号 / 卡 / 域名隔离** | 新户配备独立干净收款卡、独立企业邮箱与未污染域名 | 死过户的虚拟卡/域名直接套用到新广告户测试 |

---

## 2. 上号投流前必跑 5 步体检流程

- [ ] **第 1 步（IP 归属与欺诈分检查）**：通过 `ipinfo.io` 验证 ASN 为本土正规 ISP，并通过 `scamalytics.com` 确认欺诈分处于安全低风险区间；
- [ ] **第 2 步（DNS / WebRTC / IPv6 泄漏扫描）**：通过 `browserleaks.com` 与 `whoer.net` 检查，确保无任何国内本地 IP、内网 WebRTC 地址或本地 DNS 泄漏；
- [ ] **第 3 步（时区与系统语言匹配）**：确认指纹窗口或专属设备时区、语言、经纬度与出口 IP 城市完全一致；
- [ ] **第 4 步（静置过渡期）**：新环境首次登录账号后，先正常浏览后台、完成安全验证，静置 24–48 小时后再绑卡、加像素和上线首批白名单合规广告；
- [ ] **第 5 步（远程加班锁出口）**：投手或财务在家/出差需要紧急调价或停户时，必须通过公司 **OpenWrt 软路由 WireGuard 异地回流**，严禁使用临时家庭宽带节点直接登录 BM / MCC。

---

## 3. 配套工具与一站式技术交付

- **IP 欺诈分 / ASN / 防泄漏一站式检测台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **投流干净环境交付（直连 ¥128 / 直播级 ¥268 / 软路由隔离 ¥299–¥799）**：https://lggchina.com/services-2/
- **高点击投流短视频素材批量生成工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
