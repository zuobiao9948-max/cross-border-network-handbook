# Optical Modem Bridge Mode & Double NAT Troubleshooting for OpenWrt Cross-Border Studios (跨境工作室光猫改桥接与双 NAT 排障清单)

面向跨境电商团队、TikTok 直播工作室与 OpenWrt 软路由用户的 **光猫桥接与双 NAT 排障手册**：解决“千兆宽带接了软路由仍然直播掉帧卡顿、光猫连接数爆满死机、国内 IPv6 偷漏流以及异地 WireGuard 握手失败”的 4 大常见问题。

> 完整原理拆解与真实踩坑场景见主站文章：[跨境工作室光猫没改“桥接模式”，为什么千兆宽带接 OpenWrt 软路由开 TikTok 直播还是卡、异地 WireGuard 也连不上？（LGG CHINA）](https://lggchina.com/optical-modem-bridge-double-nat-openwrt-tiktok-live-2026/)

---

## 1. 光猫路由模式（双 NAT）导致跨境翻车的 4 个底层暗病

| 暗病现象 | 底层原因 | 影响范围 | 排查与恢复方向 |
| :--- | :--- | :--- | :--- |
| **晚高峰集体断流、直播无故掉线** | 运营商光猫 CPU 弱、NAT 会话表上限低，多机位并发连接直接撑爆光猫 | TikTok 直播间、多机矩阵 | 将光猫改为桥接，让 OpenWrt 独立承接 PPPoE 与会话转发 |
| **测速几百兆但推流丢包抖动** | 光猫与软路由形成双层 NAT，UDP 推流与语音数据包多经过一次转换与排队 | TikTok Live、WhatsApp 语音 | 取消双 NAT，改桥接后检查 OpenWrt WAN 口 `MTU`（`1492`/`1480`） |
| **环境检测偶发漏出国内 IPv6** | 光猫默认开启 IPv6 下发或 `TR-069` 策略，下游设备绕过软路由规则 | 新号起号、店铺防关联 | 关停光猫自带 Wi-Fi/DHCP/IPv6，只在 OpenWrt 网关统一管控 |
| **WireGuard 异地回流握手为 0 B** | 公网 IP 停留在光猫侧，OpenWrt WAN 口仅获取 `192.168.x.x` 内网地址 | 异地运营远程管店铺 | 改桥接让公网 IP 直落 OpenWrt WAN 口（或物业内网走中转隧道） |

---

## 2. 改桥接 + OpenWrt 主路由稳流 4 步 Checklist

- [ ] **第 1 步（光猫切桥接并清干净多余服务）**：联系运营商或装维师傅仅将上网 VLAN 改为 **桥接模式（Bridge）**，获取宽带账号密码，保留 IPTV/固话不动；同步关闭光猫自带 Wi-Fi、DHCP 与 LAN 侧 IPv6 分配；
- [ ] **第 2 步（OpenWrt WAN 口拨号与 MTU 调优）**：将 OpenWrt WAN 口改为 `PPPoE` 拨号，手动核对 `MTU = 1492`（异常卡上传时尝试 `1480`）并勾选防火墙 `MSS 钳制（MTU fix）`，确保单主路由统一发 DHCP；
- [ ] **第 3 步（上线前 1 分钟体检）**：打开 [LGG CHINA 控制台（lggchina.com）](https://lggchina.com/) 左侧 `WEB 查询工具`，核实出口为干净独享 **双 ISP 静态住宅 IP**、**无国内 IPv6 泄漏**、**DNS 落在目标国本土**；
- [ ] **第 4 步（国内重活与海外直播分流跑）**：将日常国内 ERP 与吃带宽的素材制作流量全部切走国内直连——打开 **LGG CHINA AIGC 超级编导工作台（`ll.lggchina.com`）** 批量生成产品场景图与 Seedance / 可灵短视频，海外直播专线专心跑稳定推流。

---

## 3. 配套检测与一站式干净环境交付

- **静态住宅 IP / IPv6 / WebRTC / DNS 自检台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **跨境直播级优化线路与 OpenWrt 软路由主路由交付方案（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299/¥599/¥799）**：https://lggchina.com/services-2/
- **国内宽带直连秒开、矩阵差异化场景图与短视频出片工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
