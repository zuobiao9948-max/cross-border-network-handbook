# OpenWrt AP Isolation & LAN Anti-Association Guide (多台手机配了独立住宅 IP 仍同批关联？局域网设备发现与 OpenWrt AP 隔离清单)

面向跨境工作室与 TikTok / IG 多机矩阵团队的 **局域网防关联与 OpenWrt 二层隔离清单**：解决“每台手机明明分配了不同的美国静态住宅 IP，但连在同一 Wi-Fi 下依然被 App 扫出同窝点关联、同批 0 播放或批量风控”的 4 个底层泄密隐患。

> 完整原理拆解与实战配置细节见主站文章：[每台 TikTok 手机都配了独立美国静态住宅 IP，为什么还是同批限流封号？局域网设备发现、Wi-Fi BSSID 关联与 OpenWrt AP 隔离实操（2026）](https://lggchina.com/tiktok-lan-bssid-device-discovery-openwrt-ap-isolation-2026/)

---

## 1. 为什么公网出口 IP 不同，同一 Wi-Fi 下的手机还是会互相连坐？

| 局域网泄密信号 | 底层真实发生的动作 | 高发风控平台 | 实际隐患 |
| :--- | :--- | :--- | :--- |
| **同子网 ARP 邻居互扫** | 未开隔离时，同处 `192.168.1.x` 的手机能互相发现内网 IP 与网卡 MAC | **TikTok / Amazon 卖家端 / Shopee** | 多条不同住宅 IP 背后竟是同一内网邻居，**直接判定同窝点群控** |
| **iOS 本地网络与 mDNS / AirDrop** | 设备在局域网广播 Bonjour 服务名、隔空投送状态与相邻设备信息 | **TikTok iOS / Instagram / Meta** | App 获取“本地网络”权限后，**顺着 mDNS 扫出整架子矩阵机** |
| **Wi-Fi BSSID 射频特征撞车** | 所有手机连接同一无线热点，连接 BSSID 及周边无线扫描列表完全一致 | **TikTok / Google Play / Apple ID** | 账号定位分散在全美多州，**底层射频指纹却 100% 重叠** |
| **蓝牙 BLE 近场信标互扫** | 手机紧挨摆放且长期开启蓝牙，互相交换近场信号强度与广播包 | **TikTok Shop / Meta / 亚马逊** | 物理集中摆放特征过于明显，**新号起量即触发人工复核** |

---

## 2. 彻底掐断局域网关联的 OpenWrt 隔离 4 步 Checklist

- [ ] **第 1 步（开启 OpenWrt `AP 隔离 / Isolate Clients`）**：在每个面向跨境手机的无线接口高级设置中开启 **隔离客户端**，让同 Wi-Fi 下的手机在二层交换层彻底不可见，掐断 ARP 互访与 mDNS 广播；
- [ ] **第 2 步（拆分多 SSID + 独立 VLAN 子网 + 跨网段 `DROP`）**：不同业务组使用不同虚拟无线 MAC（BSSID）的独立 SSID（如 `US-Group-A`、`US-Group-B`），分别对应独立子网与独立双 ISP 静态住宅出口，防火墙禁止子网互访；
- [ ] **第 3 步（直播专机上“有线网卡 + 端口隔离”，手机端关本地网络/蓝牙）**：高净值直播机配 Type-C/Lightning 有线网卡直插独立隔离网口，永久关闭手机 Wi-Fi、蓝牙、隔空投送与各跨境 App 的“本地网络”权限；同时把电商白底图换场景、爆款拆解与 **Seedance / 可灵** 批量出片放在**国内宽带直连的办公电脑**上打开 **LGG CHINA AIGC 超级编导工作台（`ll.lggchina.com`）** 跑完，不让工作电脑和手机进同一专网；
- [ ] **第 4 步（逐组验真出口与防泄漏状态）**：上线前用单机连对应专网打开 [LGG CHINA 控制台（lggchina.com）](https://lggchina.com/) 左侧 `WEB 查询工具` 检查 IP、ASN、IPv6 无泄漏和 DNS 一致性，确认全绿且内网互相不可达后再起号。

---

## 3. 配套检测与一站式干净隔离交付

- **静态住宅 IP / IPv6 / DNS 自检台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **OpenWrt AP 隔离 / 多 SSID 拆分 / 直播专线交付（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299/¥599/¥799）**：https://lggchina.com/services-2/
- **国内宽带直连秒开、不占手机专网通道的电商 AIGC 工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
