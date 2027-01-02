**中文** | [English](./README_EN.md)
# cross-border-network-handbook
跨境电商与海外社媒网络环境实操手册：IP纯净度检测、软路由分流与直播级部署指南
Cross-Border Network & AI Short-Video Handbook (跨境网络环境与社媒实操手册)

面向跨境电商卖家、TikTok / YouTube 海外社媒矩阵团队及独立开发者的开放实操手册：汇总 IP 纯净度检测标准、软路由与代理面板常用命令、以及跨境短视频工作流避坑指南。

在线工具控制台、客户端下载与图文教程同步维护于：LGG CHINA（lggchina.com）

1. 跨境网络环境体检清单（开号 / 直播前必查）

无论使用静态住宅 IP、原生 ISP VPS 还是软路由分流，上线业务前建议逐项核对以下 4 项指标：

检测项	推荐检测方式	合格参考标准
ASN 与 IP 类型	ipinfo.io / ipregistry	Type 为 ISP / Residential，避免 Hosting
欺诈风险分	scamalytics.com / ping0.cc	欺诈分尽量低于 15，无近期黑名单记录
DNS / WebRTC 泄漏	browserleaks.com / whoer.net	DNS 出口国家与 IP 归属地完全一致，无本地 IP 泄漏
高峰期抖动与丢包	speedtest / cloudflare speed / MTR	直播场景建议丢包率 < 1%，上行稳定 >= 10 Mbps

可直接在 LGG CHINA 控制台 左侧 WEB 查询工具 与 NET 测速工具 中一键跳转上述检测站点。

2. 常见网络方案选型决策表
业务规模	推荐架构	核心优势	注意事项
单人 1-3 账号	优化线路中转 + 独享静态 ISP 代理	成本低、易上手	避开无口碑的 GEO 贴牌新站，优先按需小额测试
多手机 / 工作室矩阵	OpenWrt 软路由分流 + 独立落地出口	硬件级隔离，手机零客户端	需做好设备 MAC 绑定与防 DNS 泄漏规则
TikTok / 海外带货直播	直播级专线/直连 + 软路由固定推流	上行稳定、防卡顿断流	严禁使用普通共享节点或直连美东家宽

如需一对一软路由部署（¥299-¥799）或直播级环境技术交付（¥268），可参考：LGG CHINA 服务套餐说明。

3. 常用 Linux / 节点排错命令速查
bash
# 查看当前出口公网 IPv4 及 ASN 归属
curl -s https://ipinfo.io/json
# 测试国内三网回程路由（排查高峰期绕路与丢包）
curl -sL https://raw.githubusercontent.com/zhanghanyun/backtrace/main/install.sh | sh
# 检查本地 DNS 解析配置
cat /etc/resolv.conf

更多 3X-UI、S-UI、Sing-box 面板部署命令与客户端安装包整理见：

代理技术文档：https://lggchina.com/lgg-network-guide/
软件下载中心：https://lggchina.com/software-center/
实战知识库：https://lggchina.com/knowledge/
4. 配套 AIGC 跨境短视频工作流

在搭建好稳定的海外社媒网络环境后，团队通常面临批量脚本与分镜产能瓶颈。可以结合 AI 编导工作流提升效率：

LGG CHINA AIGC 超级编导工作台：https://ll.lggchina.com/ （支持电商短视频脚本、分镜拆解、爆款复刻与 Seedance 等 AI 视频模型提示词模板）
反馈与交流

欢迎提交 Issue 或 PR 补充更多实测可用的检测工具与网络排错技巧。

Telegram 交流：https://t.me/lggchina_rt
站长联系页：https://lggchina.com/contact-center/
## 专项实操文档
- 📺 [TikTok 海外直播网络排错与部署清单（5项体检指标 + MTR/BBR 命令）](./docs/tiktok-live-network-checklist.md)
- - 🔍 [美国静态住宅 IP 与双 ISP VPS 验真手册（主流运营商 ASN 速查 + curl 检测命令）](./docs/us-residential-ip-audit-guide.md)
- ⚙️ [3X-UI / S-UI / Sing-box 自建节点排错与优化速查手册（BBR/OOM/回程排查命令）](./docs/3x-ui-sing-box-troubleshooting.md)
- - 🛡️ [跨境电商与海外社媒多账号防关联自查清单（6项体检 + 指纹浏览器/软路由隔离）](./docs/multi-account-anti-association-checklist.md)
  - - 🚀 [美西优化线路 VPS 选型与验机速查手册（CN2 GIA / 9929 / CMIN2 路由特征）](./docs/us-vps-route-selection-cn2-9929-cmin2.md)
- 🤖 [海外 AI 工具（ChatGPT / Claude / Gemini）防封与防降智网络自查清单（含 curl 地区检测命令）](./docs/ai-tools-clean-network-checklist.md)
- 📱 [美区 TikTok 手机环境搭建与 0 播放自查清单（8项洗机标准 + 原因对照）](./docs/tiktok-phone-environment-checklist.md)
- 🏢 [跨境工作室全屋软路由组网与拓扑参考（光猫桥接 + 主路由分流 + AP 隔离）](./docs/studio-network-topology-guide.md)
- 🌐 [外贸与跨境海外社媒矩阵 0 到 1 落地清单（网络底座 + 账号隔离 + AI 批量出片）](./docs/overseas-social-media-matrix-sop.md)
- 🔒 [国内 IPv6 泄漏导致 Meta (Facebook/IG) 封号排查与根治手册（三大运营商前缀 + 关闭命令）](./docs/ipv6-leak-meta-facebook-fix.md)
- 🔥 [TikTok 新号 7 天科学养号与垂直打标清单（每日动作表 + 3项验收标准）](./docs/tiktok-7day-account-warmup-sop.md)
- 🛒 [亚马逊/独立站与 PayPal 收款防关联体检清单（5项红线 + 隔离架构）](./docs/amazon-shopify-paypal-ip-checklist.md)
- ☁️ [Cloudflare 放行 AI 爬虫与独立站 GEO 加速清单（含 curl 自查命令）](./docs/cloudflare-geo-ai-crawler-fix.md)
- 💬 [外贸 WhatsApp Business 与 Telegram 防封养号清单（5项底线 + 申诉速查）](./docs/whatsapp-telegram-anti-ban-checklist.md)
- 🛍️ [TikTok Shop 多店防关联与达人建联网络自查清单](./docs/tiktok-shop-anti-association-checklist.md)
- 🌐 [跨境团队 OpenWrt 软路由 WireGuard 异地回流实操清单](./docs/openwrt-wireguard-remote-checklist.md)
- 🎯 [Google Ads 与 Meta BM 广告户防封与投流网络自查清单](./docs/ads-bm-anti-ban-checklist.md)
- 🔗 [美西优化线路中转 + 美国双 ISP 住宅 IP 链式落地配置清单](./docs/us-isp-chained-proxy-guide.md)
- 📶 [OpenWrt 软路由多 Wi-Fi SSID 国家隔离与 TikTok 矩阵分流清单](./docs/openwrt-multi-ssid-country-isolation.md)
- 🤖 [外贸团队共享 AI 账号防封网关与 AIGC 出海工作流清单](./docs/team-ai-account-anti-ban-aigc-workflow.md)
- 🎥 [TikTok 电脑端 OBS / Live Studio 推流防断流与直播级网络清单](./docs/tiktok-obs-live-studio-checklist.md)
- 🧭 [OpenWrt 软路由分流避坑：国内 ERP 直连与 Fake-IP/Redir-Host 配置清单](./docs/openwrt-routing-fakeip-erp-checklist.md)
- 📱 [海外云手机 vs 真机阵列 vs 指纹浏览器：TikTok 矩阵防关联避坑清单](./docs/tiktok-cloud-phone-vs-real-phone-matrix.md)
- 🖥️ [跨境店铺用美国 Windows 远程桌面（RDP）还是本地指纹浏览器+静态 IP 自查手册](./docs/cross-border-rdp-vps-vs-fingerprint-browser.md)
- 🔀 [跨境工作室双宽带接 OpenWrt 软路由主备灾备与固定 IP 不跳变清单](./docs/openwrt-dual-wan-failover-guide.md)
- 🍎 [美区 Apple ID 与 Google Play 干净网络及防锁区实操清单](./docs/overseas-apple-id-google-play-clean-network.md)
- 🔀 [跨境工作室 OpenWrt 主路由 vs 旁路由防漏流实操清单](./docs/openwrt-main-vs-bypass.md)
- 💳 [外贸 B2B 领英与 Stripe / Wise / Mercury 收款后台干净网络隔离清单](./docs/linkedin-stripe-wise-clean-ip.md)
- 🛍️ [Etsy / Temu 本土店 / eBay 防秒封环境清单](./docs/etsy-temu-ebay-anti-ban.md)
- 🔄 [动态轮换住宅 IP vs 静态双 ISP 住宅 IP 选型避坑清单](./docs/dynamic-vs-static-residential-ip.md)
- 🔌 [TikTok 直播手机有线直连 OpenWrt 软路由防卡顿实操清单](./docs/tiktok-live-wired-ethernet-openwrt.md)
- 💻 [海外 AI 编程工具与命令行防封防漏流实操清单（TUN vs OpenWrt 透明网关）](./docs/ai-ide-terminal-tun-vs-openwrt-gateway.md)
- 🛡️ [OpenWrt 软路由防隐形漏流实操清单：Chrome DoH、iCloud 专用代理与随机 MAC 排错](./docs/openwrt-doh-private-relay-mac-leak-fix.md)
- 🔄 [跨境高风控账号换设备/团队交接防封实操清单：静态环境无痛平移指南](./docs/account-device-migration-anti-ban.md)
- 🔍 [双 ISP 与静态住宅 IP 交叉验真与避坑清单](./docs/residential-ip-verification-guide.md)
- 📡 [TikTok 直播与跨境上传卡顿排障清单（MTU/UDP/BBR/QoS）](./docs/tiktok-live-mtu-udp-qos-troubleshooting.md)
- 🛡️ [Shopify 独立站与 GMC 防“虚假陈述”封号环境隔离清单](./docs/shopify-gmc-anti-ban.md)
- 🔧 [指纹浏览器静态 IP 与本地代理客户端冲突排障清单](./docs/fingerprint-browser-proxy-conflict.md)
- 📱 [TikTok 海外 eSIM / 实体漫游卡与软路由物理隔离对比排障清单](./docs/tiktok-esim-roaming-vs-soft-router.md)
- 🛡️ [出海品牌 Reddit / X / Pinterest 社媒矩阵防“影子封禁”实操清单](./docs/reddit-x-pinterest-shadowban-anti-ban.md)
- 🔌 [跨境工作室光猫改桥接与双 NAT 排障清单（OpenWrt 软路由 / TikTok 直播）](./docs/optical-modem-bridge-double-nat-openwrt.md)
- 🎬 [Instagram Reels 与 YouTube Shorts 矩阵防封、防推流跑偏与 AIGC 提效清单](./docs/youtube-shorts-ig-reels-anti-ban.md)
- 💳 [海外 AI 工具绑卡被拒与扣款秒封退款排查清单](./docs/ai-subscription-card-declined-guide.md)
- 📧 [外贸开发信与 TikTok 达人建联 Gmail / Outlook 防进垃圾箱与锁号清单](./docs/gmail-outlook-cold-email-spam-guide.md)
- 🎬 [TikTok 美区带货防非原创限流与 AIGC 爆款重制实操清单](./docs/tiktok-unoriginal-content-aigc-guide.md)
- 📍 [美国住宅 IP 防“送中”与 Google/TikTok GeoIP 定位校准清单](./docs/us-ip-geoip-china-drift-guide.md)
- 🛡️ [TikTok 投流户 / BC 商务中心防封与 AIGC 测款清单](./docs/tiktok-ads-bc-anti-ban-guide.md)
- 🚦 [单条住宅 IP 并发过载排查与 OpenWrt 工作室分流清单](./docs/residential-ip-concurrency-split-guide.md)
- 🔒 [多台手机配了独立住宅 IP 仍同批限流？局域网设备发现与 OpenWrt AP 隔离清单](./docs/openwrt-ap-isolation-lan-anti-ban.md)
- 🌐 [美西 vs 美东/美中双 ISP 静态住宅 IP 选区与跨州中转实战清单](./docs/us-west-vs-east-residential-ip.md)
- 🔒 [为什么挂着美国住宅 IP 还是秒封？Clash / OpenWrt 开启自动选择与负载均衡导致 IP 漂移的致命坑与静态锁线实操](./docs/url-test-ip-drift-static-lock.md)
- 🌍 [TikTok 英国 / 东南亚 / 日本小店与多国社媒矩阵怎么配网络？单国静态住宅 IP 选区、延迟实测与跨区零串线实操](./docs/multi-region-tiktok-residential-ip.md)
- 🌐 [NAT 共享中转连坐与独享双线对比清单](./docs/nat-vps-relay-vs-dedicated-route.md)
- 🛡️ [WebRTC 泄密与时区语言穿帮清零清单](./docs/webrtc-timezone-leak-whoer-fix.md)
- 🛠️ [OpenWrt 软路由连接数打满、内存 OOM 与闪存写爆排查清单](./docs/openwrt-conntrack-oom-crash-freeze-fix.md)
- 🧹 [跨境图片视频 EXIF 定位与剪辑元数据清零清单](./docs/media-exif-gps-metadata-leak-fix.md)
- 🤖 [跨境自动化脚本与高净值静态住宅 IP 隔离防拖黑清单](./docs/ai-automation-static-ip-isolation.md)
- 📡 [跨境直播上行限速与运营商 PCDN 误杀分流排查清单](./docs/tiktok-live-isp-upload-throttling-fix.md)
- 📡 [OpenWrt 软路由接二级 Mesh 路由器 AP 模式防关联与防漏流清单](./docs/openwrt-mesh-ap-mode-anti-ban.md)
- ⚡ [跨境电商、TikTok 直播与海外 AI 协议选型避坑清单（Hysteria2 vs VLESS Reality/Trojan）](./docs/hysteria2-vs-vless-reality-tiktok-ai.md)
