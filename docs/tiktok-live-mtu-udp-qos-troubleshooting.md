# TikTok Live & Cross-Border Upload Lag Troubleshooting (MTU / UDP / BBR / QoS 排障清单)

面向跨境电商团队与 TikTok 直播工作室的 **网络暗病排查清单**：解决“测速几百兆、延时正常，但一开直播就掉帧、传视频卡进度条、语音通话断流”的 4 大核心瓶颈。

> 完整原理拆解与真实场景分析见主站文章：[美西线路测速几百兆，开 TikTok 直播和传视频却卡成 PPT？MTU、UDP 与上行 QoS 排障指南（LGG CHINA）](https://lggchina.com/tiktok-live-upload-lag-mtu-udp-qos-troubleshooting-2026/)

---

## 1. 测速高但实战卡顿的 4 大底层原因对照

| 实战卡顿表现 | 底层原因 | 为什么测速网站查不出来 | 推荐修复动作 |
| :--- | :--- | :--- | :--- |
| **传视频/大图卡在半路、后台转圈** | **MTU 分片黑洞**（PPPoE + 隧道封装超 1500 字节） | 常规测速包与小包心跳不易触发分片丢包 | 开启 OpenWrt **MSS 钳制**，将隧道 MTU 降至 `1380` 或 `1280` |
| **TikTok 直播间掉帧、语音一卡一卡** | **UDP/QUIC 晚高峰限速与丢包** | 测速工具默认走 **TCP** 通道 | 直播推流改走 **优化线路 TCP 兜底**，浏览器可关闭不稳定 QUIC |
| **单线程上传极慢、多线程很快** | **中转 VPS 未启用 TCP BBR** | 多线程靠并发连接数硬凑总带宽 | 中转机启用 `bbr` + `fq` 拥塞控制 |
| **旁人一下载/同步，直播当场变红** | **宽带上行带宽太小被瞬间挤占** | 只测了千兆下行，忽略上行仅 30–50M | OpenWrt 开启 **SQM QoS**，预留直播设备最高上行优先级 |

---

## 2. 工作室网络“治卡顿” 4 步自查 Checklist

- [ ] **第 1 步（钳制 MTU 防分片死锁）**：进入 OpenWrt `网络 -> 防火墙` 确认已勾选 **MSS 钳制（MSS Clamping）**；若使用 WireGuard 等隧道协议，适当将 MTU 微调至 `1380` 或 `1280`；
- [ ] **第 2 步（中转机开启 BBR 提单线程）**：检查美西 CN2 GIA / 9929 中转机是否已开启 `net.ipv4.tcp_congestion_control=bbr` 与 `net.core.default_qdisc=fq`；
- [ ] **第 3 步（启用 SQM QoS 保住上行通道）**：在 OpenWrt 配置 **SQM QoS**，上行限速设为实测最大值的 85%–90%，防止同屋设备上传/网盘同步瞬间挤爆上行；
- [ ] **第 4 步（分离重型素材生产与出海发布）**：商品图处理、视频脚本拆解与 Seedance / 可灵视频生成全部留在国内本地宽带直连打开 **LGG CHINA AIGC 超级编导工作台（`ll.lggchina.com`）** 跑完，导出成品后再走隔离出海设备推送，不浪费海外线路上行带宽。

---

## 3. 配套检测工具与专线交付

- **网关分流与出口状态自查台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **CN2 GIA / 9929 直播专线及 OpenWrt 硬件分流 QoS 一站式交付（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299/¥599/¥799）**：https://lggchina.com/services-2/
- **本地直连秒开、高产能 AI 出片工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
