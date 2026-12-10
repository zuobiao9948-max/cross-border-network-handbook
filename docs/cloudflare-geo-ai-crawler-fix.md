# Cloudflare AI Crawler Unblock & GEO Indexing Checklist (Cloudflare 放行 AI 爬虫与独立站 GEO 加速清单)

面向 WordPress / 独立站出海卖家的 **Cloudflare AI 爬虫解封与 Google/Bing 快速收录检查清单**，解决套用 Cloudflare 后被 ChatGPT、Gemini、Perplexity 零收录的常见问题。

> 完整排查与实操步骤见：[海外独立站为什么 AI 不收录？Cloudflare 免费提速与解除 AI 爬虫封禁（LGG CHINA）](https://lggchina.com/cloudflare-speed-ai-bot-crawl-fix-guide-2026/)

---

## 1. 30 秒快速自查命令（macOS / Linux）

```bash
# 1. 检查 robots.txt 是否被 Cloudflare 注入了 AI 爬虫封禁规则
curl -s https://your-domain.com/robots.txt

# 2. 检查根目录 llms.txt 是否正常返回 HTTP 200
curl -sI https://your-domain.com/llms.txt | head -n 5

# 3. 模拟 Googlebot 核验 Sitemap 返回状态码与 Content-Type
curl -sI -A "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" https://your-domain.com/sitemap_index.xml | head -n 10
```

---

## 2. 上线必检 5 项 GEO 基建清单

- [ ] **关闭 `Enable Bot Preference Sync`**：防止 Cloudflare 自动往 `robots.txt` 顶部写入 `GPTBot / ClaudeBot / Google-Extended` 屏蔽规则；
- [ ] **放行 AI 策略**：在 `AI Crawl Control` 策略中将搜索、训练、代理访问均设为允许（不阻止）；
- [ ] **上线 `/llms.txt`**：用结构化 Markdown 明确品牌名称、主营服务、公开报价与核心页面 URL；
- [ ] **注入 JSON-LD Schema**：补齐 `Organization`、`Service` / `Product` 与 `FAQPage` 结构化实体数据；
- [ ] **双搜索引擎打通**：Google Search Console 提交 Sitemap，Bing Webmaster Tools 一键从 GSC 导入并启用 `IndexNow`。

---

## 3. 配套出海工具与技术交付

- **测速 / IP 纯净度 / 连通性在线检测台**：[LGG CHINA（lggchina.com）](https://lggchina.com/)
- **跨境直连 / 直播级环境 / 软路由一对一部署**（¥128–¥799）：https://lggchina.com/services-2/
- **独立站产品白底图转短视频 AI 工作台**：[LGG CHINA AIGC 超级编导工作台（ll.lggchina.com）](https://ll.lggchina.com/)
