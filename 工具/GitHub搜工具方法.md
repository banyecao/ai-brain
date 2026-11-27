# GitHub 搜现成工具的方法 + 已收藏候选（持续更新）

## 搜索方法（照抄即用）
- 通用搜索（走 api.github.com，国内稳）：
  `curl -s "https://api.github.com/search/repositories?q=<关键词+in:name,description>&sort=stars&per_page=10"`
- 判定标准：star ≥1k、最近半年有 commit、README 有中文优先
- 找到后：先看 README 的 Quick Start，能 pip/npm 装的直接装，别 fork

## 已收藏候选（2026-11-27 首搜）

### 抖音视频下载（替代手搓 Playwright 抓流）
| 工具 | star | 状态 | 备注 |
|---|---|---|---|
| jiji262/douyin-downloader | 12.7k | ✅已装(pip) | 用法：`python -m douyin_downloader <数字uid> post --dir=<目录>`；只支持 action=post/favorite（批量拉博主主页全部作品），**不支持单条短链**；user 必须是数字 uid 不是 sec_uid/链接；批量拉对标博主视频时用它 |
| Evil0ctal/Douyin_TikTok_Download_API | 21.6k | ⏳候选 | 自托管 FastAPI（支持 MCP 调用），官方 demo 站 api.douyin.wtf 端点已失效；需要稳定单条无水印解析时自己 docker 跑一套 |
| 本机手搓 grab 脚本 | - | ✅现役 | toutiao-01/grab2.py（Playwright 抓 douyinvod 流），单条最可靠，继续用 |

## 以后要搜的场景（攒需求）
- 头条后台自动化（别人有现成 mp 自动发文脚本就抄）
- 字幕烧录/视频压缩 ffmpeg 参数模板
- 抖音评论采集（做选题调研用）
