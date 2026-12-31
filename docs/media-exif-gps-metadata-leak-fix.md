# Media EXIF, GPS & Editing Metadata Sanitization Checklist (跨境图片视频 EXIF 定位与剪辑元数据清零清单)

面向跨境电商（Amazon / Etsy / Shopify / TikTok Shop）与海外社媒矩阵（TikTok / Instagram / YouTube Shorts）运营团队的 **素材底层元数据防穿帮清单**：解决“IP、软路由和手机已经洗干净，但上传实拍产品图和视频前未清除文件内置的国内 GPS 坐标、国行设备型号编码与中文剪辑时间戳，导致账号被判国内环境或批量同源关联”的隐蔽风控痛点。

> 完整原理拆解与实操细节见主站文章：[IP 和手机都洗干净了，发 TikTok / Instagram / Etsy 还是暴露国内地址或批量关联？图片视频 EXIF 坐标、设备序列与剪辑元数据清零实操（2026）](https://lggchina.com/overseas-media-exif-gps-metadata-leak-fix-2026/)

---

## 1. 图片与视频文件内最常见的 4 类隐形泄密元数据

| 元数据字段/来源 | 实际泄露信息 | 为什么改文件名/改 MD5 没用 | 高危受灾平台 |
| :--- | :--- | :--- | :--- |
| **`GPSLatitude / GPSLongitude`** | 精确的国内拍摄经纬度坐标与海拔 | 仅往文件尾追加字节改 MD5 不会删除文件头坐标 | **TikTok / Instagram / Etsy** |
| **`Make / Model / LensID`** | 拍摄设备型号（如国行 `CH/A`）与设备特征 | 多店多号上传同一台手机拍的原图直接暴露同源关系 | **Amazon / Etsy / TikTok Shop 矩阵** |
| **`Software / Encoder / CreationTime`** | 中文剪辑软件标识与东八区（`+08:00`）时间戳 | 默认导出参数直接带着国内系统时间与软件水印信息 | **TikTok 原创性审核 / YouTube Shorts** |
| **内嵌缩略图与同源母文件** | 裁剪前缩略图缓存、多号直接复用完全一样的成品文件 | 视觉指纹与底层结构高度雷同，直接连坐限流 | **全平台多账号矩阵** |

---

## 2. 将跨境图片与视频素材彻底“洗白”的 4 步 Checklist

- [ ] **第 1 步（从拍摄源头关掉位置信息）**：实拍用独立工作机并在相机设置中**永久关闭定位/地理位置记录**，严禁用日常开着 GPS 的主力机直拍后通过微信“原图”直接分发多店上传；
- [ ] **第 2 步（上传前物理剥离全部元数据）**：图片统一用 `exiftool -all= -overwrite_original` 或“导出 Web 无元数据格式”清零；视频统一用 `ffmpeg -i input.mp4 -map_metadata -1 -fflags +bitexact -c copy clean_out.mp4` 剥离全部头信息与编码注释，禁止迷信只改文件 MD5；
- [ ] **第 3 步（用 AIGC 原生直出绕开实拍环境穿帮）**：产品白底图换欧美真实居家/户外场景、爆款分镜拆解以及 **Seedance / 可灵** 带货短视频批量生成，全部放在**国内宽带直连**的 **LGG CHINA AIGC 超级编导工作台（`ll.lggchina.com`）** 跑完——天然不带国内手机硬件序列与 GPS 坐标，同时实现一店一图/一账号一钩子差异化；
- [ ] **第 4 步（洗白成品交由纯净静态专网发布）**：成片通过干净内网或离线数据线送入隔离专网终端，上线前在 [LGG CHINA 控制台（lggchina.com）](https://lggchina.com/) 左侧 `WEB 查询工具` 核验出口双 ISP 静态住宅 IP、DNS 与时区全绿后再发布。

---

## 3. 配套检测与一站式干净隔离交付

- **静态住宅 IP 与环境防泄漏自检台**：[LGG CHINA 控制台（lggchina.com）](https://lggchina.com/)
- **独享美西优化直连 / 直播专线 / OpenWrt 硬件隔离交付（直连 ¥128 / 直播级 ¥268 / 软路由 ¥299/¥599/¥799）**：https://lggchina.com/services-2/
- **国内宽带直连秒开、原生欧美场景直出的 AIGC 编导工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
