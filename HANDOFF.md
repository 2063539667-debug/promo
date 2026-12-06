# 任务交接：落地页要做到「百度能搜到」（电脑端执行）

> 手机端已完成的都已上线、可验证。剩余部分需要域名、备案、百度站长账号，手机端做不了。

## 一、现状（已验证）

| 项 | 值 | 验证 |
|---|---|---|
| 站点源码 | `/root/workspace/promo-site/` | index.html / robots.txt / sitemap.xml / .nojekyll |
| GitHub 仓库 | https://github.com/2063539667-debug/promo | public，可 clone |
| 线上地址 | https://2063539667-debug.github.io/promo/ | fetch 200，7052B，title 正常 |
| 收录提交 | IndexNow | api.indexnow.org 202，bing.com 200 |
| 页面内容 | 餐厅探店推广落地页 | 6 个区块 + FAQ + 加微信（复制按钮） |

**当前页面只差一个真实微信号**（现在写的是 `YOUR_WECHAT_ID`），改 `index.html` 第 1 处 `YOUR_WECHAT_ID` 后重推即可。

## 二、为什么现在百度搜不到（四条根因，缺一不可解）

1. **github.io 在国内大量网络不可访问**，百度蜘蛛抓取超时，抓不到就不收录。
2. **无备案的海外域名**在百度权重极低，新站基本进不了有效索引。
3. **单页纯营销内容**，百度判为低质页，收录了也不给排名。
4. **没在百度搜索资源平台验证站点**，也没提交 sitemap、没做主动推送。

## 三、电脑端执行清单（按顺序，前两步不做后面全白费）

### 第 1 步：拿一个域名
- 阿里云 / 腾讯云，`.com` 或 `.cn`，¥50–80/年。
- 记录选好的域名，下文记作 `DOMAIN`。

### 第 2 步：选托管（决定要不要备案）
| 方案 | 备案 | 国内访问 | 百度收录速度 |
|---|---|---|---|
| 国内云主机（阿里云/腾讯云轻量） | **必须 ICP 备案，7–20 天** | 快 | 快，首选 |
| 香港 / 新加坡主机 | 不用 | 中等 | 慢一些，可用 |
| Cloudflare Pages（免费） | 不用 | 时快时慢 | 慢 |
| 继续用 GitHub Pages | 不用 | 大多打不开 | **基本不收录，别用** |

### 第 3 步：把站点传上去
电脑上：
```bash
git clone https://github.com/2063539667-debug/promo.git
# 把 index.html / robots.txt / sitemap.xml / .nojekyll 放到网站根目录
```
- 把 `robots.txt` 和 `sitemap.xml` 里的 `2063539667-debug.github.io/promo` 全部替换成 `https://DOMAIN`。
- `index.html` 里 `canonical`、`og:url`、JSON-LD 的 `url` 三处也要换成 `https://DOMAIN/`。

### 第 4 步：百度搜索资源平台验证 + 提交
1. 打开 https://ziyuan.baidu.com ，用百度账号登录。
2. 「用户中心 → 站点管理 → 添加网站」，填 `https://DOMAIN`。
3. 选验证方式：**HTML 文件验证**最简单——下载它给的 `baidu_verify_xxxx.html`，放到网站根目录，访问 `https://DOMAIN/baidu_verify_xxxx.html` 能打开即通过。
4. 验证通过后：「数据引入 → 链接提交 → sitemap」提交 `https://DOMAIN/sitemap.xml`。
5. 「链接提交 → 主动推送」拿 token，用下面命令推送：

```bash
curl -H 'Content-Type:text/plain' --data-binary @urls.txt \
"http://data.zz.baidu.com/urls?site=https://DOMAIN&token=YOUR_TOKEN"
# urls.txt 每行一个完整 URL
```

PowerShell 版：
```powershell
$body = "https://DOMAIN/"
Invoke-WebRequest -Uri "http://data.zz.baidu.com/urls?site=https://DOMAIN&token=YOUR_TOKEN" `
  -Method Post -Body $body -ContentType "text/plain"
```

6. 同页提交 `https://DOMAIN/sitemap.xml`，每天配额有限，只推新页面。

### 第 5 步：把单页扩成多页（决定能不能排上去）
百度对单页营销站给分很低。至少再做 5 个页面，同一套样式：
- `/fuwu.html` 服务详情（每个服务一段，讲清交付物、周期、价格区间）
- `/anli.html` 案例（店名可模糊，写清做了什么、结果数字）
- `/jiage.html` 价格（套餐档位、包含什么、不包含什么）
- `/wenda.html` 常见问题（20 条以上，一问答一段）
- `/guanyu.html` 关于（谁在做、做了多久、联系方式）

每页都要有：独立 `<title>`、`<meta description>`、`<h1>`、canonical、加进 `sitemap.xml`。

### 第 6 步：等与看
- 提交后 3–15 天进索引，用 `site:DOMAIN` 查。
- 「百度搜索资源平台 → 数据统计 → 索引量」看是否在涨。
- 每周新增 1 篇内容页，连续 4 周，比一次性铺 20 页有效。

## 四、微信号改哪里
`index.html` 里搜 `YOUR_WECHAT_ID`，只有 1 处（`<div class="id" id="wxid">`），改掉即可。
另外 `<title>`、`<h1>`、正文里的「探店推广工作室」是示例业务，换成真实业务后重推。

## 五、验证命令（改完在电脑上跑）
```bash
curl -sI https://DOMAIN/ | head -1          # 期望 200
curl -s https://DOMAIN/robots.txt           # 期望含 Sitemap: 行
curl -s https://DOMAIN/sitemap.xml | head   # 期望含 https://DOMAIN/
```
