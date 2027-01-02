# OpenWrt Secondary Router & Mesh AP Mode Anti-Ban Checklist (OpenWrt 软路由接二级 Mesh 路由器 AP 模式防关联与防漏流清单)

面向跨境电商工作室与 TikTok 矩阵团队的 **二级无线路由 / Mesh 组网防踩坑清单**：解决“在 OpenWrt 软路由后端直接接入小米/华硕/TP-Link Mesh 路由器后，由于默认开启双层路由（DHCP + NAT）、IPv6/DNS 偷偷泄漏以及无线双频漫游切频，导致 OpenWrt 无法识别单台手机、多账号集体关联封号、TikTok 直播间频繁掉线”的常见组网故障。

> 完整原理拆解与实操细节见主站文章：[OpenWrt 软路由后面接小米/华硕/TP-Link Mesh 路由器覆盖 Wi-Fi，为什么 TikTok 还是批量关联、直播卡顿掉线？二级路由“AP 模式 vs 路由模式”防漏流避坑实操（2027）](https://lggchina.com/openwrt-mesh-secondary-router-ap-mode-anti-ban-2027/)

---

## 1. 二级无线路由“默认路由模式” vs “半吊子插 LAN 口” vs “纯 AP 模式”对照表

| 对比项目 | 二级路由默认路由模式（插 WAN 口） | 乱插 LAN 口但忘关 DHCP / IPv6 | 纯 AP 模式（有线回程）+ OpenWrt 统一接管 |
| :--- | :--- | :--- | :--- |
| **单台设备识别能力** | **失效**（所有手机被打包成 1 个路由 MAC，OpenWrt 无法单机分流） | 两个 DHCP 抢发地址，设备随机串线漏流 | **100% 透明**（每台手机独立拿 OpenWrt 网段与固定出口） |
| **DNS 与 IPv6 防泄漏** | **极高风险**（二级路由自带国产 DNS 或偷开本地 IPv6 穿透） | 偶发跳回国内默认 DNS，平台秒抓异常 | **零泄漏**（DNS 与 IPv6 统一在 OpenWrt 网关层接管封死） |
| **直播间稳帧与防漫游** | 双层 NAT 加 2.4G/5G 自动跳频，直播极易卡死踢断 | 内网 IP 冲突导致掉线断播 | 单层直达 + 锁定 5G 频段，**晚高峰推流高稳不断线** |
| **多国家多区隔离扩展** | 无法做多国分流隔离 | 极易串区封号 | 配合支持 VLAN 的商用 AP / 多口软路由实现**零串线物理隔离** |

---

## 2. 修复软路由后端无线 Mesh 漏流与关联的 4 步 Checklist

- [ ] **第 1 步（切换纯 AP 模式 / 彻底关停二级 DHCP）**：将小米/华硕/TP-Link 等二级无线路由设为 **AP 模式（有线中继）**；若机型无 AP 开关，则手动关闭其 DHCP、IPv6 分配、UPnP 与内置加速插件，并将网线改插至二级路由的 **LAN 口**，由上游 OpenWrt 统一发号；
- [ ] **第 2 步（关闭双频合一 + 强制有线回程）**：关闭 `2.4G/5G 双频合一`，业务手机锁定纯 **5GHz** Wi-Fi（固定信道，降低跨节点漫游切频导致的直播断流）；多节点 Mesh 之间必须用网线连接走**有线回程**；
- [ ] **第 3 步（开启无线 AP 隔离 + 剥离 AIGC 生产流量）**：开启无线客户端隔离防止手机互相扫 ARP 邻居；主力直播机优先走 **Type-C 转网口有线直连**；电商白底图换场景、爆款分镜与 **Seedance / 可灵** 批量短视频生产全部放在国内直连办公口打开 **LGG CHINA AIGC 超级编导工作台（`ll.lggchina.com`）** 跑完，不挤占海外无线与代理通道；
- [ ] **第 4 步（终端核验真直通）**：在 OpenWrt 后台确认能看到每台手机的真实 MAC 与独立内网 IP，并用手机在 [LGG CHINA 控制台（lggchina.com）](https://lggchina.com/) 左侧 `WEB 查询工具` 验证出口仅显示指定的独享静态住宅 IP 且无 DNS/IPv6 泄漏。

---

## 3. 配套检测与一站式干净隔离交付

- **出口 IP 纯净度与防泄漏自检台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **美西优化直连 / TikTok 直播级专线 / 多区物理隔离 OpenWrt 交付（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299/¥599/¥799）**：https://lggchina.com/services-2/
- **国内宽带直连秒开、零挤占无线专网的 AIGC 出片工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
