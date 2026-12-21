# Residential & Dual-ISP IP Verification Guide (双 ISP 与静态住宅 IP 交叉验真与避坑清单)

面向跨境电商卖家、TikTok 矩阵团队与 AI 工具重度用户的 **住宅 IP 体检防骗清单**：识别 Ping0 假绿标、区分真双 ISP 与机房广播段，用 5 步交叉测试验明 IP 真身。

> 完整原理拆解与常见检测骗局见主站文章：[Ping0 绿标不等于真家宽？双 ISP 与静态住宅 IP 的 5 个检测骗局及交叉验真指南（LGG CHINA）](https://lggchina.com/residential-ip-scamalytics-ping0-verification-guide-2026/)

---

## 1. 主流 IP 检测工具核心指标与盲区对比

| 检测工具 | 核心查看字段 | 常见误区 / 被绕过盲区 | 实战参考权重 |
| :--- | :--- | :--- | :--- |
| **ipinfo.io** | `asn.type` & `company.type`（`isp` vs `hosting`） | 极少数刚转手 IP 段的库更新有 1–2 周延迟 | **极高**（判断是否为真双 ISP 第一关） |
| **IP2Location** | `Usage Type`（`ISP/MOB` vs `DCH`）& `Proxy Type` | 看不到同段邻居实时发包行为 | **极高**（电商店铺与社媒风控核心参考库） |
| **Scamalytics** | 历史欺诈分（`Fraud Score 0–100`） | 易被同 `/24` 网段邻居连累导致分数偏高 | **中等**（辅助排雷，不可唯分数论） |
| **Ping0.cc** | 综合风控值、家宽百分比展示 | **极易出现假绿标**（广播改定位即可刷绿） | **较低**（仅作辅助，不可单独作为上线依据） |
| **bgp.he.net / WHOIS** | `OrgName` 注册主体 & BGP 上游接入商 | 纯英文网络工程数据，门槛较高 | **极高**（识别“欧洲/亚洲公司广播假美西原生”终极手段） |

---

## 2. 新静态 IP 上线前 5 步交叉验真清单

在登录 Amazon、TikTok Shop、PayPal、Stripe 或 Claude 付费账号前，请逐项打勾核验：

- [ ] **第 1 步（排除本地环境泄漏）**：打开 [LGG CHINA 控制台](https://lggchina.com/) `WEB 查询工具`，确认当前出口 IP、系统时区、语言一致，且 **零 WebRTC 内网暴露、零 IPv6 泄漏、零 DNS 漂移**；
- [ ] **第 2 步（核验 `ipinfo.io` 双属性）**：检查 `asn.type` 与 `company.type`，尽量确保至少 `company.type` 为 `isp`（双 ISP 优先选两者均为 `isp`），拒绝全 `hosting` 伪装住宅；
- [ ] **第 3 步（核对 `bgp.he.net` 真实归属）**：排查 `Whois` 注册公司与上游线路，过滤掉“海外小壳公司通过 BGP 广播强改定位到美西”的假原生段；
- [ ] **第 4 步（查询 `IP2Location` 代理标签）**：确认 `Usage Type` 非纯 `DCH`，且 `Proxy Type` 未被标记为 `PUB`（公共代理）或高频烂段；
- [ ] **第 5 步（小号真实握手测验）**：用备用测试环境挂上该 IP 访问 Google 搜索、Cloudflare 盾站点及目标平台登录页，确认 **不弹循环人机验证** 后再放入主力环境。

---

## 3. 配套检测工具与纯净交付方案

- **上线前 IP/DNS/WebRTC/IPv6 一键体检台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **先验真再交付的纯净双 ISP 落地与 OpenWrt 软路由隔离方案（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299/¥599/¥799）**：https://lggchina.com/services-2/
- **国内本地直连、不占海外线路的电商短视频脚本与分镜工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
